# Home Lab Architecture (`home-lab-architecture`)

Documentation of a hands-on home network, virtualization, and security appliance lab built on bare-metal hardware, a WatchGuard Firebox T40, Proxmox VE, and managed switching.

## Repository Structure

- [`docs/device-configuration.md`](docs/device-configuration.md) — Gateway pass-through and cascaded routing notes, WatchGuard Firebox T40 interface/SNAT/policy configuration, and bare-metal/hypervisor setup details.
- [`troubleshooting/troubleshooting-guide.md`](troubleshooting/troubleshooting-guide.md) — Diagnostic procedures and postmortem notes for boot/storage/display/power issues, Proxmox/management networking, public-facing reachability/SNAT/policies, and unlicensed WatchGuard T40 behavior.

## Troubleshooting Case Studies

Full diagnostic steps and postmortem notes live in [`troubleshooting/troubleshooting-guide.md`](troubleshooting/troubleshooting-guide.md):

1. **[UEFI Secure Boot & Storage Controller Visibility](troubleshooting/troubleshooting-guide.md#1-uefi-secure-boot--storage-controller-visibility)** — Disabling UEFI Secure Boot and switching storage controller modes (RAID/Intel RST to AHCI) so bare-metal installers detect local drives.
2. **[Linux Kernel & Display Initialization (`nomodeset` / GRUB)](troubleshooting/troubleshooting-guide.md#2-linux-kernel--display-initialization-nomodeset--grub)** — Passing `nomodeset` at boot to clear graphics initialization hangs and persisting kernel parameters in GRUB.
3. **[Always-On Host Sleep & Power Management](troubleshooting/troubleshooting-guide.md#3-always-on-host-sleep--power-management)** — Masking sleep/suspend targets so bare-metal lab nodes stay reachable instead of entering unintended sleep states.
4. **[Proxmox Bridges, Out-of-Band Management & IP/DHCP Alignment](troubleshooting/troubleshooting-guide.md#4-proxmox-bridges-out-of-band-management--ipdhcp-alignment)** — Separating out-of-band management traffic from primary host bridges (`vmbr0`) and resolving static IP vs. DHCP conflicts.
5. **[AT&T Gateway, Public-Facing Reachability, SNAT & WatchGuard Policies](troubleshooting/troubleshooting-guide.md#5-att-gateway-public-facing-reachability-snat--watchguard-policies)** — Validating AT&T IP Passthrough and cascaded routing alongside WatchGuard SNAT mappings and firewall policy ordering.
6. **[WatchGuard Firebox T40 Lab Mode (No Feature Key)](troubleshooting/troubleshooting-guide.md#6-watchguard-firebox-t40-lab-mode-no-feature-key)** — Handling single outbound connection limits via Trusted interface Static MAC/IP Address Binding, WebBlocker checks on expired licenses, and hardware resets.