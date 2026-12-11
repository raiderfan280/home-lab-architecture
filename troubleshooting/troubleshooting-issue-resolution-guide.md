# Troubleshooting Guide

## 1. UEFI Secure Boot & Storage Controller Visibility
- **Symptom:** Local disks do not appear during bare-metal OS installation or pre-boot checks block booting.
- **Resolution:** Disable UEFI Secure Boot in firmware settings when required and switch the storage controller mode from RAID/Intel RST to AHCI so the installer sees attached drives.

## 2. Linux Kernel & Display Initialization (`nomodeset` / GRUB)
- **Symptom:** Display hangs or shows a black screen during Linux installation or boot.
- **Resolution:** Append `nomodeset` to the kernel boot parameters to get to a working console, then add `nomodeset` to `GRUB_CMDLINE_LINUX_DEFAULT` in `/etc/default/grub` and regenerate GRUB (`update-grub`) so the fix persists across reboots.

## 3. Always-On Host Sleep & Power Management
- **Symptom:** A bare-metal server or lab host becomes unreachable over the network after sitting idle due to sleep/suspend.
- **Resolution:** Mask systemd sleep/suspend targets (`sleep.target`, `suspend.target`, `hibernate.target`, `hybrid-sleep.target`) on hosts that must stay continuously online.

## 4. Proxmox Bridges, Out-of-Band Management & IP/DHCP Alignment
- **Symptom:** Reachability issues or address collisions across Proxmox host interfaces, management interfaces, and local subnets.
- **Resolution:** Separate out-of-band management (iDRAC) from Proxmox `vmbr0` bridge/guest traffic and verify static IP assignments do not collide with active DHCP scopes.

## 5. AT&T Gateway, Public-Facing Reachability, SNAT & WatchGuard Policies
- **Symptom:** External/public-facing access, cascaded routing, or port-specific reachability (such as `ProxMox Server` on TCP `8006`) fails or hits unexpected filtering.
- **Resolution:** Verify AT&T IP Passthrough (`Passthrough` / `DHCPS-dynamic` / `0:0:10:0` lease) and Cascaded Router settings (`192.168.1.210` / `192.168.100.0/24`), confirm the WatchGuard `External` interface (`192.168.1.210/24`, gateway `192.168.1.254`) and `Proxmox` SNAT (`External -> 192.168.100.2`), and check policy order, source/destination addresses, and IPS/Tor exit node blocking settings in the WatchGuard policy list.

## 6. WatchGuard Firebox T40 Lab Mode (No Feature Key)
- **Symptom:** Only one outbound connection works, traffic is unexpectedly blocked under an expired subscription, or the appliance needs a clean slate without a feature key.
- **Resolution:** Use **Static MAC/IP Address Binding** under the Trusted interface advanced settings to control which client uses the single outbound connection, check **WebBlocker** settings when expired features block traffic, and perform a hardware factory reset by holding the reset button at power-on until the Attention light flashes, then power cycling.