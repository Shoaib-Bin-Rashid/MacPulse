# MacPulse

> Automatic Keep-Awake Utility with Optional Advanced Controls for macOS

MacPulse is a native macOS menu bar keep-awake utility designed for everyday production use. It keeps your Mac awake automatically while connected to power, with optional timed sessions, display sleep controls, and battery safety protection.

Built with native AppKit, Objective-C, and Apple IOKit frameworks, MacPulse uses event-driven hardware power notifications (`IOPSNotificationCreateRunLoopSource`) rather than polling loops, delivering `0.0%` idle CPU and `~15.8 MiB` steady-state RSS on Apple Silicon.

---

## Key Features

- **Smart Awake (Automatic):** Automatically acquires `PreventUserIdleSystemSleep` when AC power is connected (or on desktop Macs) and releases it immediately on disconnect.
- **Timed Awake:** Quick countdown presets (`15m`, `30m`, `45m`, `1h`, `2h`, `4h`, `8h`, or custom duration) backed by a sleep-aware monotonic clock (`mach_continuous_time` + `NSWorkspaceDidWakeNotification`). Reverts cleanly to Smart Awake on expiry or cancellation.
- **Always Awake (with Battery Safety Cutoff):** Keeps your Mac awake continuously on both AC and battery power, automatically disengaging if battery charge drops to or below a configurable threshold (default `40%`, clamped `10%–80%`).
- **Keep Display On:** Optional `PreventUserIdleDisplaySleep` control (default: OFF so displays sleep normally). Automatically disengages if battery drops to or below the safety threshold.
- **Launch at Login:** Native `SMAppService.mainAppService` registration with macOS System Settings approval detection.
- **Universal Binary:** Native fat Mach-O executable supporting both Apple Silicon (`arm64`) and Intel (`x86_64`) on macOS `13.0+`.

---

## Architecture & Priority Arbitration

MacPulse routes all hardware events, timer ticks, and user preferences through a single deterministic priority arbiter (`MPPriorityArbiter`) backed by a thread-safe `os_unfair_lock` dual assertion manager (`MPPowerManager`):

```text
MPPowerSourceMonitor (IOKit 250ms debounce) ─┐
MPTimedAwakeManager  (mach_continuous_time) ─┼─► MPPriorityArbiter ─► MPPowerManager ─► powerd (IOKit)
MPAppSettings        (NSUserDefaults)       ─┘
```

Priority order:

$$\text{Always Awake (Battery Safe)} \succ \text{Timed Awake (Countdown)} \succ \text{Smart Awake (AC/Desktop)} \succ \text{Disabled}$$

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the complete system diagram, concurrency invariants, and subsystem breakdown.

---

## Verified Benchmarks (Apple Silicon M1, 8 GB RAM)

Measured directly on **Apple M1 (8 GiB RAM, `arm64`, macOS 26.2 Build `25C56`)** — full data and reproduction commands in [docs/BENCHMARKS_M1_8GB.md](docs/BENCHMARKS_M1_8GB.md):

| Metric | Measured Result |
| :--- | :--- |
| **Universal Binary (`MacPulse.app/Contents/MacOS/MacPulse`)** | `340,096` bytes (`332.1 KiB`: `172.1 KiB` `arm64` + `143.0 KiB` `x86_64`) |
| **App Bundle (`build/MacPulse.app`)** | `1.12 MiB` (`1,148 KiB` on disk) |
| **Release Disk Image (`dist/MacPulse.dmg`, UDZO)** | `2,379,166` bytes (`2.27 MiB`) |
| **Steady-State Memory / CPU (active assertion, `02:38:10` uptime)** | `15.8 MiB` RSS (`16,144 KB`), `0.0%` CPU |
| **Cold-Start Idle Memory / CPU (`t = 5s` isolated launch)** | `46.3 MiB` RSS (`47,376 KB`), `0.0%` CPU |
| **Headless Self-Tests (`--selftest`)** | `10 / 10 PASS` (`1.413s`) |
| **Tier 1 E2E Regression (`10` suites)** | `52 / 52 PASS` (`39.039s`) |
| **Tier 5 Adversarial Stress (`4` harnesses, `3,840`-state matrix)** | `4 / 4 PASS` (`10.098s`; matrix alone: `0.687s`) |
| **Install Transaction Hardening (`test_install_transaction.sh`)** | `20 / 20 PASS` (`72.530s`) |
| **Total Verified Automated Checks** | **`86 / 86 PASS` (`0` failures)** |

---

## Installation

### Option 1: Prebuilt DMG (GitHub Releases)

1. Download `MacPulse.dmg` and `SHA256SUMS.txt` from the [GitHub Releases](https://github.com/Shoaib-Bin-Rashid/MacPulse/releases) page.
2. Verify integrity via SHA-256 before mounting:
   ```bash
   shasum -a 256 -c SHA256SUMS.txt
   ```
   Expected `v1.0.0` digest:
   ```text
   e9d3d6bfcb0469b6b0317924c378e9a2a220379047651de5494e53140bc4e592  MacPulse.dmg
   ```
3. Open `MacPulse.dmg` and drag **MacPulse.app** into **Applications**.
4. **First-launch Gatekeeper note:** `v1.0.0` is ad-hoc signed (`TeamIdentifier=not set`) and not Apple-notarized. If macOS Gatekeeper blocks first launch, allow it via **System Settings -> Privacy & Security -> Open Anyway**, or run:
   ```bash
   xattr -dr com.apple.quarantine /Applications/MacPulse.app
   ```
   See [KNOWN_LIMITATIONS.md](KNOWN_LIMITATIONS.md) for details.

### Option 2: Build from Source

#### Prerequisites
- macOS `13.0` or later
- Xcode Command Line Tools (`xcrun clang`, `lipo`, `codesign`, `iconutil`)

#### Build & Install Commands
```bash
# Build universal bundle strictly inside build/MacPulse.app (no system mutations)
./build.sh

# Validate, stage, and atomically install to /Applications/MacPulse.app (with rollback safety)
./build.sh --install

# Build, install, and launch immediately
./build.sh --open

# Clean up any legacy duplicate copy in ~/Applications
./build.sh --clean-legacy

# Recover safely from an interrupted installation transaction
./build.sh --recover

# Package distributable UDZO disk image (dist/MacPulse.dmg)
./scripts/package.sh
```

---

## Testing & Verification

All automated tests run against an isolated `NSUserDefaults` suite (`com.shoaib.macpulse.tests`) and leave production preferences untouched:

```bash
# 1. In-app deterministic headless self-tests (10/10 PASS)
./build/bin/MacPulse --selftest

# 2. Tier 1 E2E regression suite (10 suites, 52/52 PASS)
./Tests/run_e2e_tests.sh --tier 1

# 3. Tier 5 adversarial & empirical stress suite (5,000 lock ops, 3,840-state matrix, debounce, pmset lifecycle)
./Tests/tiers/tier5_adversarial/run_adversarial_tests.sh

# 4. Atomic installer transaction hardening suite (20/20 PASS)
./Tests/test_install_transaction.sh

# 5. Kernel assertion leak check (confirm zero MacPulse assertions remain after quit)
pmset -g assertions
```

---

## Documentation Index

- [Architecture & System Dataflow](docs/ARCHITECTURE.md)
- [Apple Silicon M1 8GB Benchmarks](docs/BENCHMARKS_M1_8GB.md)
- [3,840-State Exhaustive Matrix Methodology](docs/STATE_MATRIX_3840_METHODOLOGY.md)
- [Changelog](CHANGELOG.md)
- [Known Limitations](KNOWN_LIMITATIONS.md)
- [Legal & Trademarks](docs/LEGAL.md)

---

## Legal & License

MacPulse is licensed under the MIT License. Copyright (c) 2026 Shoaib Bin Rashid.  
See [LICENSE](LICENSE) and [docs/LEGAL.md](docs/LEGAL.md) for full license terms and trademark acknowledgments.
