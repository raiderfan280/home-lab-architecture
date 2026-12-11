# Home Lab Architecture & Engineering Runbooks

A bare-metal virtualization, network segmentation, and endpoint security lab built with enterprise servers, managed switching, a hardware firewall, and heterogeneous Windows/Linux endpoints.

## Objectives

* Build and administer a segmented, multi-subnet lab environment isolated from daily home network traffic.
* Practice endpoint provisioning, remote administration (SSH, WinRM, iDRAC), log collection, and attack/defense workflows.
* Document repeatable configuration steps and structured root-cause analyses for bare-metal hardware, firmware, and networking issues.

## Topology Overview

```mermaid
flowchart TD
    INET[Upstream / Internet<br/>AT&T Gateway & IP Passthrough] --> WG[WatchGuard Firebox T40<br/>Perimeter, SNAT & Policy Enforcement]
    WG --> SW[Aruba Managed Switch<br/>VLAN / Segment Distribution]
    SW --> T140[Dell PowerEdge T140<br/>Bare-Metal Proxmox VE]
    SW --> DL360[HP ProLiant DL360<br/>Secondary Server Node]
    SW --> X1[ThinkPad X1 Carbon<br/>Bare-Metal Kali Linux Analyst Node]
    SW --> FLEET[Endpoint Fleet<br/>HP EliteBooks & Linux Targets]
    T140 --> VMBR0[vmbr0: Management / Host Network]
    T140 --> VMBR1[vmbr1: Isolated Lab Segment]
```

## Hardware & Role Roster

| Node / Appliance | Role | OS / Firmware | Key Focus Areas |
| :--- | :--- | :--- | :--- |
| **Dell PowerEdge T140** | Primary Hypervisor & SIEM/VM Host | Proxmox VE (Bare-Metal) | ZFS/LVM storage, Linux bridges (`vmbr0` / `vmbr1`), iDRAC out-of-band management, VMs/LXCs |
| **HP ProLiant DL360** | Secondary Enterprise Compute Node | Enterprise Server / Hypervisor | Multi-host virtualization, storage controller verification, on-demand power scheduling |
| **WatchGuard Firebox T40** | Perimeter & Zone Segmentation | Fireware OS | Trusted/Optional zone isolation, SNAT (`Proxmox`), explicit allow/deny firewall policies, lab mode Static MAC/IP binding |
| **Aruba Switch** | Layer 2 Switching & Segmentation | ArubaOS-Switch | Physical port segmentation, VLAN isolation, uplink/trunk verification |
| **ThinkPad X1 Carbon** | Security Analyst & Recon Workstation | Kali Linux (Bare-Metal) | Nmap, Wireshark, `tcpdump`, SSH, `ufw` hardening, Timeshift snapshots |
| **HP EliteBook Fleet** | Windows Endpoint Targets | Windows 11 / Enterprise | Local provisioning, Defender telemetry, WinRM (Private profile), ICMP/RDP testing |
| **IdeaPad Flex 14** | On-Demand Linux Target | Lubuntu | SSH target practice, GRUB recovery, power/sleep stabilization |
| **MacBook Air (macOS)** | Central Management Console | macOS Monterey | SSH/SCP administration, Wireshark, VS Code, Proxmox Web UI management |

## Repository Structure

* [`docs/device-configuration.md`](docs/device-configuration.md) — AT&T gateway pass-through and cascaded routing notes, WatchGuard Firebox T40 interface/SNAT/policy configuration, and bare-metal/hypervisor setup details.
* [`troubleshooting/troubleshooting-guide.md`](troubleshooting/troubleshooting-guide.md) — Diagnostic procedures and postmortem notes for boot/storage/display/power issues, Proxmox/management networking, public-facing reachability/SNAT/policies, and unlicensed WatchGuard T40 behavior.

## Troubleshooting Case Studies

Full diagnostic steps and postmortem notes live in [`troubleshooting/troubleshooting-guide.md`](troubleshooting/troubleshooting-guide.md):

1. [**UEFI Secure Boot & Storage Controller Visibility**](troubleshooting/troubleshooting-guide.md#1-uefi-secure-boot--storage-controller-visibility) — Disabling UEFI Secure Boot and switching storage controller modes (RAID/Intel RST to AHCI) so bare-metal installers detect local drives.
2. [**Linux Kernel & Display Initialization (`nomodeset` / GRUB)**](troubleshooting/troubleshooting-guide.md#2-linux-kernel--display-initialization-nomodeset--grub) — Passing `nomodeset` at boot to clear graphics initialization hangs and persisting kernel parameters in GRUB.
3. [**Always-On Host Sleep & Power Management**](troubleshooting/troubleshooting-guide.md#3-always-on-host-sleep--power-management) — Masking sleep/suspend targets so bare-metal lab nodes stay reachable instead of entering unintended sleep states.
4. [**Proxmox Bridges, Out-of-Band Management & IP/DHCP Alignment**](troubleshooting/troubleshooting-guide.md#4-proxmox-bridges-out-of-band-management--ipdhcp-alignment) — Separating out-of-band management traffic from primary host bridges (`vmbr0`) and resolving static IP vs. DHCP conflicts.
5. [**AT&T Gateway, Public-Facing Reachability, SNAT & WatchGuard Policies**](troubleshooting/troubleshooting-guide.md#5-att-gateway-public-facing-reachability-snat--watchguard-policies) — Validating AT&T IP Passthrough and cascaded routing alongside WatchGuard SNAT mappings and firewall policy ordering.
6. [**WatchGuard Firebox T40 Lab Mode (No Feature Key)**](troubleshooting/troubleshooting-guide.md#6-watchguard-firebox-t40-lab-mode-no-feature-key) — Handling single outbound connection limits via Trusted interface Static MAC/IP Address Binding, WebBlocker checks on expired licenses, and hardware resets.