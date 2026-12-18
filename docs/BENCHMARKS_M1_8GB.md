# MacPulse Benchmarks (Apple Silicon M1, 8 GB RAM)

All metrics in this document were measured directly on Apple Silicon hardware with zero simulated or estimated values.

---

## Testbed Environment

| Property | Measured Value |
| :--- | :--- |
| **Hardware** | Apple M1 (`machdep.cpu.brand_string`) |
| **Architecture** | `arm64` (`uname -m`) |
| **Unified Memory** | 8 GiB (`8,589,934,592` bytes via `sysctl -n hw.memsize`) |
| **Operating System** | macOS 26.2 (Build `25C56` via `sw_vers`) |
| **App Version** | MacPulse `1.0.0` (Build `1`, commit `24e294e`) |

---

## Binary & Distribution Footprint

Measured via `stat -f "%z %N"`, `du -sk`, `lipo -detailed_info`, `hdiutil imageinfo`, and `shasum -a 256`:

| Artifact | Exact Size (Bytes) | Human-Readable | Notes |
| :--- | ---: | :--- | :--- |
| `build/bin/MacPulse` | `306,488` | `299.3 KiB` | Universal Mach-O (`x86_64` + `arm64`, unsigned) |
| `build/MacPulse.app/Contents/MacOS/MacPulse` | `340,096` | `332.1 KiB` | Ad-hoc signed Universal Mach-O (`x86_64` + `arm64`) |
| — `x86_64` Mach-O slice | `146,416` | `143.0 KiB` | `CPU_TYPE_X86_64`, offset `16384` |
| — `arm64` Mach-O slice | `176,256` | `172.1 KiB` | `CPU_TYPE_ARM64`, offset `163840` |
| `build/MacPulse.app` (bundle on disk) | — | `1,148 KiB` (`1.12 MiB`) | Includes `Info.plist`, `AppIcon.icns`, `_CodeSignature` |
| `dist/MacPulse.app.zip` | `902,644` | `881.5 KiB` | Zipped app bundle |
| `dist/MacPulse.dmg` | `2,379,166` | `2.27 MiB` (`2.38 MB`) | UDZO compressed (`12,759,040` bytes uncompressed, ratio `0.697`) |

### Release DMG Checksum (`dist/SHA256SUMS.txt`)
```text
e9d3d6bfcb0469b6b0317924c378e9a2a220379047651de5494e53140bc4e592  MacPulse.dmg
```
Verified via `shasum -a 256 -c SHA256SUMS.txt` (`MacPulse.dmg: OK`).

---

## Memory (RSS) & CPU Telemetry

MacPulse uses an event-driven `IOPSNotificationCreateRunLoopSource` runloop callback rather than a polling timer. Telemetry was captured using `ps -o rss=,vsz=,pcpu=` under two real operating conditions:

### 1. Cold-Start Launch Window (Isolated Benchmark Instance)
Launched `./build/MacPulse.app/Contents/MacOS/MacPulse` with `MACPULSE_DEFAULTS_SUITE=com.shoaib.macpulse.bench`, sampled once per second for 5 seconds, then cleanly terminated via `SIGTERM` (exit code `-15`, zero lingering `pmset` assertions):

| Sample Time | RSS (KB) | RSS (MiB) | CPU (%) | Phase |
| :---: | ---: | ---: | ---: | :--- |
| `t = 1s` | `47,424` | `46.3 MiB` | `28.2%` | AppKit framework + `NSStatusItem` cold initialization |
| `t = 2s` | `47,744` | `46.6 MiB` | `1.2%` | Post-launch settle |
| `t = 3s` | `47,744` | `46.6 MiB` | `0.0%` | Idle (event-driven runloop asleep) |
| `t = 4s` | `47,376` | `46.3 MiB` | `0.0%` | Idle |
| `t = 5s` | `47,376` | `46.3 MiB` | `0.0%` | Idle |

### 2. Steady-State Long-Running Instance
Measured via read-only `ps -o pid=,rss=,vsz=,pcpu=,etime=` against an active production `/Applications/MacPulse.app/Contents/MacOS/MacPulse` process holding `PreventUserIdleSystemSleep` on AC power after `02:38:10` uptime:

| Metric | Measured Value |
| :--- | :--- |
| **Steady-State RSS** | `16,144 KB` (`15.8 MiB`) |
| **Steady-State CPU** | `0.0%` |
| **Active Kernel Assertion** | `PreventUserIdleSystemSleep` (`MacPulse: Keeping system awake while charging`) |

*Note:* Initial launch RSS reflects AppKit/Cocoa framework pages mapped on startup; once macOS reclaims cold startup pages, steady-state resident memory drops to `~15.8 MiB` with `0.0%` CPU utilization.

---

## Automated Verification Suite Execution Timings

All four verification suites were executed sequentially on this Apple M1 (8 GB) host and timed with Python `time.perf_counter()`:

| Verification Suite | Command | Passed / Total | Failed | Measured Runtime |
| :--- | :--- | :---: | :---: | ---: |
| **Headless Self-Tests** | `./build/bin/MacPulse --selftest` | `10 / 10` | `0` | `1.413s` |
| **Tier 1 E2E Regression (10 suites)** | `./Tests/run_e2e_tests.sh --tier 1` | `52 / 52` | `0` | `39.039s` |
| **Tier 5 Adversarial Stress (4 harnesses)** | `./Tests/tiers/tier5_adversarial/run_adversarial_tests.sh` | `4 / 4` | `0` | `10.098s` |
| **Install Transaction Hardening** | `./Tests/test_install_transaction.sh` | `20 / 20` | `0` | `72.530s` |
| **Total Verified** | — | **`86 / 86`** | **`0`** | **`123.080s`** |

### Standalone Compiled Stress Harness Timings (Excluding Compilation)

| Stress Binary | Workload | Exit Code | Measured Runtime |
| :--- | :--- | :---: | ---: |
| `./build/bin/test_power_manager_stress` | 500 null releases + 1,000 sequential transitions + 5,000 concurrent ops (10 threads on `os_unfair_lock`) | `0` | `0.239s` |
| `./build/bin/test_arbiter_exhaustive_matrix` | Full 3,840-state Cartesian product against formal oracle (4 invariants/state = 15,360 checks) | `0` | `0.687s` |
| `./build/bin/test_debounce_stress` | 50-burst rapid hardware event coalescing + async/sync `stopMonitoring` cancellation + dealloc safety | `0` | `1.687s` |

---

## Reproducing These Benchmarks

```bash
# Hardware & OS metadata
sw_vers
sysctl -n machdep.cpu.brand_string hw.memsize

# Universal binary verification
lipo -detailed_info build/MacPulse.app/Contents/MacOS/MacPulse

# DMG integrity verification
(cd dist && shasum -a 256 -c SHA256SUMS.txt)

# Full verification suites
./build/bin/MacPulse --selftest
./Tests/run_e2e_tests.sh --tier 1
./Tests/tiers/tier5_adversarial/run_adversarial_tests.sh
./Tests/test_install_transaction.sh
```
