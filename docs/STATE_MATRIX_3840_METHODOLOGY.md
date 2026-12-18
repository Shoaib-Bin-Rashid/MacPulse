# 3,840-State Exhaustive Arbiter Matrix Methodology

This document describes the formal input space, oracle specification, checked invariants, and reproducible execution procedure implemented in [`Tests/tiers/tier5_adversarial/test_arbiter_exhaustive_matrix.m`](../Tests/tiers/tier5_adversarial/test_arbiter_exhaustive_matrix.m) to verify [`MPPriorityArbiter`](../Sources/MacPulseNative/MPPriorityArbiter.m).

---

## Purpose

Power-management bugs typically occur at edge intersections: for example, toggling **Always Awake** on a portable Mac right at the battery safety boundary while a **Timed Awake** session is active and **Keep Display On** is enabled. Rather than relying solely on hand-picked unit cases, MacPulse exhaustively evaluates the Cartesian product of every arbiter input dimension against an independent mathematical oracle.

---

## State Space Dimensions (`3,840` Total States)

The harness instantiates a real `MPPriorityArbiter`, a real `MPPowerManager` (issuing real IOKit assertions), an isolated `MPAppSettings` instance (`com.shoaib.macpulse.tests`), and an `MPMockPowerMonitor` subclass overriding hardware telemetry getters (`isACConnected`, `batteryPercentage`, `isCharging`, `isDesktop`).

It iterates across 8 nested dimensions:

| # | Dimension Variable | Maps To | Cardinality | Tested Values |
| :-: | :--- | :--- | :-: | :--- |
| 1 | `reqAlways` | `settings.alwaysAwake` | `2` | `{ NO, YES }` |
| 2 | `reqTimed` | `arbiter.isTimedAwakeActive` | `2` | `{ NO, YES }` |
| 3 | `reqSmart` | `settings.keepAwakeWhileCharging` | `2` | `{ NO, YES }` |
| 4 | `reqAllowDisplay` | `settings.allowDisplaySleep` (`!keepDisplayAwake`) | `2` | `{ NO, YES }` |
| 5 | `reqAC` | `mockMonitor.isACConnected` | `2` | `{ NO, YES }` |
| 6 | `reqDesk` | `mockMonitor.isDesktop` | `2` | `{ NO, YES }` |
| 7 | `reqBattery` | `mockMonitor.batteryPercentage` | `12` | `{ -1, 0, 5, 10, 15, 20, 25, 30, 40, 50, 75, 100 }` |
| 8 | `reqThreshold` | `settings.batterySafetyThreshold` | `5` | `{ 10, 20, 30, 40, 50 }` |

$$\text{Total States} = 2 \times 2 \times 2 \times 2 \times 2 \times 2 \times 12 \times 5 = 64 \times 60 = 3{,}840$$

*Scope note on threshold bounds:* The exhaustive matrix sweeps representative threshold levels `{10, 20, 30, 40, 50}` across all battery boundary conditions (`-1` desktop sentinel, `0%`, below-threshold, exact-boundary `==`, and above-threshold up to `100%`). Full runtime threshold clamping `[10, 80]` is separately verified in `./build/bin/MacPulse --selftest` across `{-5, 0, 9, 10, 40, 80, 81, 100}`.

---

## Independent Oracle Specification

For each of the 3,840 input tuples, the harness triggers `[arbiter evaluateEffectiveState]` and compares actual runtime state against the formal specification oracle:

```text
isPortableOnBattery     = (!reqDesk) && (!reqAC)
shouldCutoff            = reqAlways && isPortableOnBattery && (reqBattery >= 0) && (reqBattery <= reqThreshold)
isBatteryBelowThreshold = isPortableOnBattery && (reqBattery >= 0) && (reqBattery <= reqThreshold)

expectedMode =
    if reqAlways && !shouldCutoff      -> MPActiveModeAlwaysAwake
    else if reqTimed                   -> MPActiveModeTimedAwake
    else if reqSmart && (reqAC || reqDesk) -> MPActiveModeSmartAwake
    else                               -> MPActiveModeDisabled

expectedSystem  = (expectedMode != MPActiveModeDisabled)
expectedDisplay = expectedSystem && (!reqAllowDisplay) && (!isBatteryBelowThreshold)
```

---

## Checked Invariants (15,360 Total Assertions)

For every single one of the 3,840 states, the harness asserts 4 invariants (`3,840 × 4 = 15,360` checks):

1. **Battery Cutoff Detection:** `arbiter.isBatteryCutoffActive == shouldCutoff`
   - Verifies cutoff triggers strictly on portable Macs on battery when `0 <= battery <= threshold`, never on desktop Macs (`reqDesk == YES`), never on AC power (`reqAC == YES`), and never for the desktop sentinel (`battery == -1`).
2. **Mode Priority Arbitration:** `arbiter.currentMode == expectedMode`
   - Verifies strict total ordering `Always Awake (Battery Safe) > Timed Awake > Smart Awake (AC/Desktop) > Disabled`, including clean fallback from a cutoff-disengaged Always Awake state to Timed Awake if a timed session is active.
3. **System Sleep Assertion Consistency:** `pm.isSystemSleepPrevented == expectedSystem`
   - Verifies live `MPPowerManager` IOKit assertion state matches the active mode.
4. **Display Sleep Assertion Safety:** `pm.isDisplaySleepPrevented == expectedDisplay`
   - Verifies display sleep is *never* prevented when system sleep is allowed (`!expectedSystem`), when `allowDisplaySleep == YES`, or when a portable Mac is at or below its battery safety threshold.

---

## Isolation & Cleanup Guarantees

- Uses `MPAppSettings sharedSettingsWithSuiteName:@"com.shoaib.macpulse.tests"` and calls `[settings resetSuite]` before and after execution so user preferences in `com.shoaib.macpulse` are untouched.
- Detaches `kMPAppSettingsDidChangeNotification` during per-iteration batch setup so intermediate half-configured mutations do not trigger premature arbitration.
- Calls `[arbiter stop]` and `[pm releaseAllAssertions]` prior to exit so zero kernel power assertions remain.

---

## Reproducing the Verification

Run via the Tier 5 adversarial runner (compiles and executes all 4 harnesses):

```bash
./Tests/tiers/tier5_adversarial/run_adversarial_tests.sh
```

Or compile and run the 3,840-state matrix binary directly:

```bash
xcrun clang -fobjc-arc -O2 -arch arm64 -mmacosx-version-min=13.0 \
  -framework Cocoa -framework IOKit \
  -ISources/MacPulseNative \
  Sources/MacPulseNative/MPPowerManager.m \
  Sources/MacPulseNative/MPAppSettings.m \
  Sources/MacPulseNative/MPPowerSourceMonitor.m \
  Sources/MacPulseNative/MPPriorityArbiter.m \
  Tests/tiers/tier5_adversarial/test_arbiter_exhaustive_matrix.m \
  -o build/bin/test_arbiter_exhaustive_matrix

./build/bin/test_arbiter_exhaustive_matrix
```

### Verified Output (Apple M1, 8 GB RAM, macOS 26.2)
```text
>>> [STRESS 2] Starting MPPriorityArbiter Exhaustive State Matrix Harness...
>>> [STRESS 2 PASS] All 3840 state combinations matched specification oracle 100%.
```
- **Result:** `3,840 / 3,840` states matched oracle (`0` failures)
- **Measured Runtime:** `0.687s`
