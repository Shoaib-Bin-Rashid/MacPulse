# Known Limitations

This document records the honest engineering constraints, platform boundaries, and packaging trade-offs of MacPulse `v1.0.0`.

---

## 1. Ad-Hoc Code Signing & Gatekeeper (Not Notarized)
- **Current State:** The `v1.0.0` universal bundle (`MacPulse.app` / `MacPulse.dmg`) is signed with an **ad-hoc signature** (`codesign --force --sign -`, `TeamIdentifier=not set`) and is **not notarized** with a paid Apple Developer ID certificate.
- **Impact:** When downloaded from GitHub Releases in a browser, macOS Gatekeeper attaches the `com.apple.quarantine` extended attribute and displays a warning on first launch ("Apple could not verify MacPulse...").
- **Workarounds:**
  1. **System Settings approval:** Attempt to open `MacPulse.app`, then go to **System Settings -> Privacy & Security** and click **Open Anyway**, or remove quarantine explicitly after verifying the SHA-256 checksum:
     ```bash
     xattr -dr com.apple.quarantine /Applications/MacPulse.app
     ```
  2. **Build from source:** Compile locally using Xcode Command Line Tools (`./build.sh --install`) so no quarantine flag is applied.

---

## 2. Closed-Lid Sleep (Hardware SMC Clamshell Enforcement)
- On Apple Silicon and Intel MacBooks, closing the physical lid triggers hardware sleep enforced by the System Management Controller (SMC) unless the Mac is in **Clamshell Mode** (connected to AC power, an external display, and an external keyboard/mouse).
- User-space IOKit power assertions (`PreventUserIdleSystemSleep`) intentionally cannot override closed-lid sleep on battery power due to Apple thermal and safety architecture. MacPulse does not use private kernel APIs or `pmset disablesleep` root hacks.

---

## 3. DarkWake Network Throttling When Display Sleeps
- By design, MacPulse allows the display to sleep (`Keep Display On` defaults to OFF) while keeping the CPU awake via `PreventUserIdleSystemSleep`.
- When the display turns off on macOS (entering **DarkWake**), macOS power management (`networkoversleep = 0` by default) may throttle background Wi-Fi interfaces and Bonjour/mDNS discovery packets.
- Existing TCP sessions typically stay alive, but unsolicited inbound AirPlay, Screen Sharing, or mDNS discovery requests may occasionally time out until the display wakes. Enabling **Keep Display On** avoids DarkWake if continuous inbound mDNS/screen-mirroring responsiveness is required.

---

## 4. System-Wide IOKit Assertion Union Semantics
- macOS `powerd` evaluates power assertions as a system-wide logical OR across all running processes.
- If MacPulse has **Keep Display On** disabled (holding zero `PreventUserIdleDisplaySleep` assertions), the screen can still stay awake if *another* process holds `PreventUserIdleDisplaySleep` (for example, `caffeinate -d`, video conferencing apps, or virtual HID drivers generating `UserIsActive` events).
- Use `pmset -g assertions` to inspect which PID owns an active display or system sleep assertion.

---

## 5. Launch at Login Approval (`SMAppService`)
- MacPulse uses Apple's native `SMAppService.mainAppService` API (macOS 13+).
- On first registration—especially with an ad-hoc signed bundle—macOS may report `SMAppServiceStatusRequiresApproval`. When this occurs, MacPulse exposes an approval prompt and opens **System Settings -> General -> Login Items** so you can authorize background launch.
- Launch at Login requires the app bundle to reside in a persistent location (such as `/Applications/MacPulse.app`), not inside a mounted read-only DMG volume.

---

## 6. Supported macOS Versions
- **Minimum Supported OS:** macOS `13.0` (Ventura) or later (`LSMinimumSystemVersion = 13.0`), required for `SMAppService`.
- **Supported Architectures:** Universal binary supporting Apple Silicon (`arm64`) and Intel (`x86_64`).
- **Verified Host:** Tested empirically on Apple Silicon M1 (8 GB RAM) running macOS `26.2` (Build `25C56`).
- Older macOS versions (`12.x` Monterey and earlier) are unsupported.
