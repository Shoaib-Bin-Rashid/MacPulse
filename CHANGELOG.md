# Changelog

All notable changes to MacPulse are documented in this file. Commit hashes reference the repository history on `main`.

---

## [1.0.0] — Initial Open-Source Release

### Core Engine & Power Management
- **Native Universal Engine (`b682ba4`):** Built complete native Objective-C / AppKit / IOKit engine (`MPPowerSourceMonitor`, `MPPriorityArbiter`, `MPPowerManager`, `MPTimedAwakeManager`, `MPAppSettings`, `MPStatusMenuController`, `MPAboutWindowController`) compiled as a universal Mach-O binary (`arm64` + `x86_64`) targeting macOS 13.0+.
- **Event-Driven Power Monitoring (`b682ba4`):** Implemented zero-polling power source observation via `IOPSNotificationCreateRunLoopSource` with 250 ms main-queue debounce coalescing and automatic desktop Mac detection.
- **Battery Safety Cutoff & Display Sleep Controls (`3854b09`, `d58cfb6`):** Set default battery safety threshold to `40%` (clamped `[10%, 80%]`), added battery-cutoff protection for **Keep Display On**, and positioned **Keep Display On** above **Battery Safety Threshold** in the menu bar UI.
- **Sleep-Aware Monotonic Countdown Timer (`30a33e4`):** Replaced wall-clock timing in `MPTimedAwakeManager` with `mach_continuous_time()` and `NSWorkspaceDidWakeNotification` wake reconciliation so Timed Awake sessions account accurately for sleep intervals (`POWER-003`). Renamed display toggle label to **Keep Display On** (`QA-002`).

### Security, Isolation & Lifecycle Hardening
- **Single-Instance Guard & Step 1 Polish (`3d4bc05`):** Added `NSRunningApplication` check plus non-blocking POSIX `flock` single-instance guard (`SEC-001`), alongside UX and power-lifecycle refinements (`UX-002`, `SCOPE-002`, `UX-004`, `POWER-004`).
- **Injectable Test Defaults Isolation (`4f5a033`):** Added `MACPULSE_DEFAULTS_SUITE` and `sharedSettingsWithSuiteName:` (`com.shoaib.macpulse.tests`) so `--selftest` and E2E runs never mutate user preferences (`QA-001`).

### Build, Packaging & Atomic Installer Hardening
- **Icon, Legal & Documentation Sync (`20b1f23`):** Refined `AppIcon.icns`, added [`docs/LEGAL.md`](docs/LEGAL.md), and synchronized user/CLI documentation (`UX-003`, `BRAND-001`, `DOC-001`).
- **Build Safety & Test Reconciliation (`e5ac87b`):** Hardened `build.sh` so default builds stay strictly inside `build/MacPulse.app`, reconciled Tier 1 test classifications, and updated legal wording (Step 2.1).
- **Atomic Installation Transactions & Rollback (`9064d79`, `24e294e`):** Implemented pre-swap bundle validation (`Info.plist`, `CFBundleIdentifier`, universal `arm64`/`x86_64` slices, code signature), atomic swap with `SIGTERM`/`SIGINT` rollback traps, shared interprocess lock, `--recover` SIGKILL recovery, `--clean-legacy` foreign-app protection, and the 20-case `Tests/test_install_transaction.sh` verification suite (Steps 2.2 & 2.3).

### Release Documentation & Verification Polish
- Added [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), [`docs/BENCHMARKS_M1_8GB.md`](docs/BENCHMARKS_M1_8GB.md), [`docs/STATE_MATRIX_3840_METHODOLOGY.md`](docs/STATE_MATRIX_3840_METHODOLOGY.md), [`KNOWN_LIMITATIONS.md`](KNOWN_LIMITATIONS.md), and `dist/SHA256SUMS.txt`.
- Verified `86 / 86` automated checks passing (`10/10` headless self-tests, `52/52` Tier 1 E2E, `4/4` Tier 5 adversarial stress including `3,840/3,840` arbiter state matrix, and `20/20` install transaction hardening) on Apple M1 (8 GB RAM, macOS 26.2).
