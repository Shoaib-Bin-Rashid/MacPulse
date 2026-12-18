# MacPulse Architecture

MacPulse is a native macOS menu bar keep-awake utility (`LSUIElement = true`) written in Objective-C using AppKit, IOKit, and ServiceManagement. It avoids polling loops by subscribing to hardware power source notifications on the main `CFRunLoop` and routing all state transitions through a deterministic priority arbiter.

---

## System Dataflow & Component Graph

```mermaid
flowchart LR
    subgraph Hardware["macOS Kernel & Frameworks"]
        IOPS["IOPSNotificationCreateRunLoopSource\n(IOKit Power Sources)"]
        WAKE["NSWorkspaceDidWakeNotification"]
        POWERD["powerd / IOPMLib\n(PreventUserIdleSystemSleep /\nPreventUserIdleDisplaySleep)"]
        SM["SMAppService.mainAppService\n(Launch at Login)"]
    end

    subgraph Core["MacPulseNative Core"]
        MON["MPPowerSourceMonitor\n(250ms Debounce + Generation Guard)"]
        TIMER["MPTimedAwakeManager\n(mach_continuous_time Countdown)"]
        SET["MPAppSettings\n(NSUserDefaults / Suite Isolation)"]
        ARB["MPPriorityArbiter\n(Deterministic 4-Tier Arbiter)"]
        PM["MPPowerManager\n(os_unfair_lock Dual Assertions)"]
    end

    subgraph Surface["UI, Lifecycle & Verification"]
        MENU["MPStatusMenuController\n+ MPLoginItemManager"]
        ABOUT["MPAboutWindowController"]
        MAIN["main.m\n(flock Single-Instance Guard +\n--selftest Headless Runner)"]
    end

    IOPS -->|"Hardware power event"| MON
    WAKE -->|"Wake reconciliation"| TIMER
    MON -->|"onPowerSourceChange"| ARB
    TIMER -->|"onTick / onCompletion"| ARB
    SET -->|"kMPAppSettingsDidChangeNotification"| ARB
    ARB -->|"applyStateWithSystemSleepPrevented:\ndisplaySleepPrevented:reason:"| PM
    PM -->|"IOPMAssertionCreateWithName /\nIOPMAssertionRelease"| POWERD
    ARB -->|"onStateChanged /\nonBatteryCutoffEngaged"| MENU
    MENU -->|"User toggles & timed presets"| SET
    MENU -->|"Start / cancel timer"| TIMER
    MENU -->|"Register / unregister"| SM
    MENU -->|"Open utility panel"| ABOUT
    MAIN -->|"Normal launch"| MENU
    MAIN -->|"--selftest (com.shoaib.macpulse.tests)"| ARB
    MAIN -->|"--selftest"| PM
```

---

## Core Subsystems

### 1. Event-Driven Power Monitor (`MPPowerSourceMonitor`)
- **Files:** `Sources/MacPulseNative/MPPowerSourceMonitor.h`, `Sources/MacPulseNative/MPPowerSourceMonitor.m`
- **Mechanism:** Registers a `CFRunLoopSourceRef` via `IOPSNotificationCreateRunLoopSource` on `CFRunLoopGetMain()` in `kCFRunLoopCommonModes`. No background polling timer is used.
- **Debounce & Race Safety:** Hardware power notifications are coalesced over a `250 ms` window on the main dispatch queue (`dispatch_after`). A monotonic `_generation` counter and `_isStopped` flag guard against stale callbacks firing after `stopMonitoring` or object deallocation.
- **Desktop Detection:** Parses `IOPSCopyPowerSourcesInfo()` and `IOPSCopyPowerSourcesList()`. If no internal battery (`kIOPSInternalBatteryType` with `kIOPSIsPresentKey`) is present, sets `isDesktop = YES`, `isACConnected = YES`, `batteryPercentage = -1`, and `isCharging = NO`.

### 2. Deterministic Priority Arbiter (`MPPriorityArbiter`)
- **Files:** `Sources/MacPulseNative/MPPriorityArbiter.h`, `Sources/MacPulseNative/MPPriorityArbiter.m`
- **Priority Hierarchy:**
  1. **Tier 1 — Always Awake (`MPActiveModeAlwaysAwake`):** Active when `settings.alwaysAwake == YES`, unless the machine is a portable Mac on battery (`!isDesktop && !isACConnected`) with `batteryPercentage >= 0 && batteryPercentage <= settings.batterySafetyThreshold`. When tripped, `isBatteryCutoffActive` is set to `YES`, `settings.alwaysAwake` is disengaged to `NO`, and `onBatteryCutoffEngaged` fires.
  2. **Tier 2 — Timed Awake (`MPActiveModeTimedAwake`):** Active when `MPTimedAwakeManager.isActive` (or test hook `isTimedAwakeActive`) is `YES` and Tier 1 is not active.
  3. **Tier 3 — Smart Awake (`MPActiveModeSmartAwake`):** Active when `settings.keepAwakeWhileCharging == YES` and `(isACConnected || isDesktop)` is `YES`.
  4. **Tier 4 — Disabled (`MPActiveModeDisabled`):** Normal macOS sleep behavior; both system and display assertions are released.
- **Display Sleep Guard:** `preventDisplay` is enabled strictly when `preventSystem && settings.keepDisplayAwake && !isBatteryBelowThreshold`. If a portable Mac on battery drops to or below `batterySafetyThreshold`, `settings.keepDisplayAwake` is automatically disengaged to `NO`.
- **Re-Entrancy Guard:** An `_isEvaluating` boolean guard prevents recursive re-entry when `evaluateEffectiveState` disengages `alwaysAwake` or `keepDisplayAwake` inside `MPAppSettings`.

### 3. Thread-Safe Dual Assertion Manager (`MPPowerManager`)
- **Files:** `Sources/MacPulseNative/MPPowerManager.h`, `Sources/MacPulseNative/MPPowerManager.m`
- **Locking:** Protects `_systemAssertionID` and `_displayAssertionID` with `os_unfair_lock`.
- **IOKit Assertions:**
  - System sleep: `kIOPMAssertionTypePreventUserIdleSystemSleep`
  - Display sleep: `kIOPMAssertionTypePreventUserIdleDisplaySleep`
- **Invariant Ordering:** `applyStateWithSystemSleepPrevented:displaySleepPrevented:reason:` enforces `effectivePreventDisplay = preventSystem && preventDisplay`. Display assertions are always released *before* system assertions are released, and created *after* system assertions are acquired, guaranteeing the system never holds an orphaned display assertion without a system assertion.
- **Double-Release & Crash Safety:** Assertion IDs are atomically swapped to `kIOPMNullAssertionID` prior to calling `IOPMAssertionRelease`, making repeated releases idempotent no-ops (preventing `0xe00002c2` kernel errors). On abnormal termination (`SIGKILL`), macOS `powerd` reclaims assertions automatically via Mach port death.

### 4. Sleep-Aware Countdown Engine (`MPTimedAwakeManager`)
- **Files:** `Sources/MacPulseNative/MPTimedAwakeManager.h`, `Sources/MacPulseNative/MPTimedAwakeManager.m`
- **Monotonic Clock:** Computes target expiry using `mach_continuous_time()` scaled with `mach_timebase_info`, ensuring countdowns advance accurately even across forced system sleep (unlike `mach_absolute_time()` or wall-clock `NSDate`).
- **Wake Reconciliation:** Observes `NSWorkspaceDidWakeNotification` to immediately reconcile expired timers upon wake. Supports injectable `timeProvider` closures for deterministic headless self-testing.

### 5. Settings & Test Isolation (`MPAppSettings`)
- **Files:** `Sources/MacPulseNative/MPAppSettings.h`, `Sources/MacPulseNative/MPAppSettings.m`
- **Persistence:** Stores preferences under bundle domain `com.shoaib.macpulse` with `CFPreferencesAppSynchronize`.
- **Clamping:** `batterySafetyThreshold` defaults to `40%` and clamps writes to `[10, 80]`; corrupted out-of-range persisted values fall back to `40%`.
- **Suite Isolation:** Setting `MACPULSE_DEFAULTS_SUITE` (or calling `sharedSettingsWithSuiteName:@"com.shoaib.macpulse.tests"`) redirects all reads and writes to an isolated `NSUserDefaults` domain so automated tests never touch production user settings.

### 6. Menu Bar UI, Login Service & Entrypoint (`MPStatusMenuController`, `main.m`)
- **Menu & Login Items:** `MPStatusMenuController` renders the `NSStatusItem` menu (`NSApplicationActivationPolicyAccessory`) and delegates Launch at Login registration to `MPLoginItemManager`, which wraps `SMAppService.mainAppService` (`registerAndReturnError:`, `unregisterAndReturnError:`, and `openSystemSettingsLoginItems` for `SMAppServiceStatusRequiresApproval`).
- **Single-Instance Guard (`main.m`):** Combines `NSRunningApplication` bundle checks with a non-blocking POSIX `flock(LOCK_EX | LOCK_NB)` lock file in `NSTemporaryDirectory()`. Bypassed when `MACPULSE_DEFAULTS_SUITE` is set for isolated E2E testing.
- **Headless Self-Test Runner (`--selftest`):** Invoked directly from `main()` before `NSApplication` launch, running 10 deterministic subsystem checks against `com.shoaib.macpulse.tests` and releasing all IOKit assertions before exiting.

---

## Related Documentation
- [Apple Silicon M1 8GB Benchmarks](BENCHMARKS_M1_8GB.md)
- [3,840-State Matrix Verification Methodology](STATE_MATRIX_3840_METHODOLOGY.md)
- [Known Limitations](../KNOWN_LIMITATIONS.md)
- [Legal & Trademarks](LEGAL.md)
