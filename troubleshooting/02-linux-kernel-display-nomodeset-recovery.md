# Case Study 02: Linux Kernel & Display Initialization (`nomodeset`)

## Symptom
Following bare-metal Linux installation on laptop hardware, booting hung on a black screen with a blinking cursor or froze permanently after entering idle/sleep states.

## Root Cause
1. **Kernel Mode Setting (KMS) Conflict:** Early GPU driver initialization conflicted with laptop display hardware during boot handoff.
2. **ACPI Sleep/Suspend Instability:** Power management defaults triggered deep suspend/hibernate states that failed to resume cleanly on AC-powered lab laptops.

## Fix
1. Booted using Safe Graphics / `nomodeset` at the GRUB prompt, then persisted `GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nomodeset"` and `GRUB_TIMEOUT=5` in `/etc/default/grub` followed by `sudo update-grub`.
2. Rebuilt font and locale caches (`fc-cache -fv`, `dpkg-reconfigure locales`) where post-upgrade display manager transitions affected rendering.
3. Disabled desktop power-management sleep actions and masked `sleep.target`, `suspend.target`, `hibernate.target`, and `hybrid-sleep.target` via `systemctl mask`.

## Verification
* Verified clean cold boots directly to the display manager and confirmed SSH responsiveness across extended uptime windows.
