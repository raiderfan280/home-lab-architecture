# Lab Build & Endpoint Provisioning Runbook

## 1. Bare-Metal Hypervisor & Server Baseline
* Verify firmware/BIOS settings (virtualization extensions enabled, storage controller mode aligned with target OS/hypervisor).
* Separate out-of-band management cabling (iDRAC) from production/lab NIC uplinks (`nic0` -> `vmbr0`, `nic1` -> `vmbr1`).
* Confirm storage pools (`local` for ISOs/templates, `local-lvm` or ZFS pools for VM disks) before deploying workloads.

## 2. Kali Linux Analyst Workstation Baseline
* Create a dedicated non-root administrative user with `sudo` privileges.
* Enable `ufw` host firewall rules allowing only necessary inbound management traffic.
* Configure `openssh-server` for key-based or controlled management access from the primary admin console.
* Create baseline system snapshots with Timeshift prior to major package upgrades or custom tool builds.

## 3. Windows Target Provisioning Checklist
* Complete local offline provisioning (`OOBE\BYPASSNRO` where applicable) and assign a deterministic static IP or DHCP reservation.
* Set the active network profile from `Public` to `Private` before enabling `Enable-PSRemoting` (WinRM).
* Allow inbound ICMPv4 echo requests in Windows Defender Firewall so lab inventory scans (`ping` / Nmap) accurately verify host availability.
* Tune power settings (`powercfg`) to prevent unexpected sleep states during telemetry collection.

## 4. On-Demand Linux Target Baseline
* Enable OpenSSH (`sshd`) for remote shell and log-collection testing.
* Mask sleep/suspend/hibernate systemd targets on plugged-in lab laptops to prevent headless session drops.
