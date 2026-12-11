# Home Lab Architecture & Engineering Runbooks

A bare-metal virtualization, network segmentation, and endpoint telemetry lab built across enterprise servers, managed switching, a dedicated perimeter firewall, and heterogeneous Windows/Linux endpoints.

## Objectives
* Build and administer a segmented, multi-subnet lab environment isolated from daily home network traffic.
* Practice endpoint provisioning, remote administration (SSH, WinRM, iDRAC), log collection, and attack/defense workflows.
* Document repeatable configuration steps and structured root-cause analyses for bare-metal hardware, firmware, and networking issues.

## Topology Overview

```mermaid
flowchart TD
    WAN[Upstream / Internet] --> FW[WatchGuard Firebox T40<br/>Perimeter & Policy Enforcement]
    FW --> SW[Aruba Managed Switch<br/>VLAN / Segment Distribution]
    SW --> PVE[Dell PowerEdge T140<br/>Bare-Metal Proxmox VE]
    SW --> DL360[HP ProLiant DL360<br/>Secondary Server Node]
    SW --> KALI[ThinkPad X1 Carbon<br/>Bare-Metal Kali Linux Analyst Node]
    SW --> ENDPOINTS[Endpoint Fleet<br/>HP EliteBooks & Linux Targets]
    PVE --> VMBR0[vmbr0: Management / Upstream Bridge]
    PVE --> VMBR1[vmbr1: Isolated Lab Segment]
```

## Hardware & Role Roster

| Node / Appliance | Role | OS / Firmware | Key Focus Areas |
| :--- | :--- | :--- | :--- |
| **Dell PowerEdge T140** | Primary Hypervisor & SIEM/VM Host | Proxmox VE (Bare-Metal) | ZFS/LVM storage, Linux bridges (`vmbr0`/`vmbr1`), iDRAC out-of-band management, VMs/LXCs |
| **HP ProLiant DL360** | Secondary Enterprise Compute Node | Enterprise Server / Hypervisor | Multi-host virtualization, storage controller verification, on-demand power scheduling |
| **WatchGuard Firebox T40** | Perimeter & Zone Segmentation | Fireware OS | Trusted/Optional zone isolation, DHCP pools, explicit allow/deny firewall policies |
| **Aruba Switch** | Layer 2 Switching & Segmentation | ArubaOS-Switch | Physical port segmentation, VLAN isolation, uplink/trunk verification |
| **ThinkPad X1 Carbon** | Security Analyst & Recon Workstation | Kali Linux (Bare-Metal) | Nmap, Wireshark, `tcpdump`, SSH, `ufw` hardening, Timeshift snapshots |
| **HP EliteBook Fleet** | Windows Endpoint Targets | Windows 11 / Enterprise | Local provisioning, Defender telemetry, WinRM (`Private` profile), ICMP/RDP testing |
| **IdeaPad Flex 14** | On-Demand Linux Target | Lubuntu | SSH target practice, GRUB recovery, power/sleep stabilization |
| **MacBook Air (macOS)** | Central Management Console | macOS Monterey | SSH/SCP administration, Wireshark, VS Code, Proxmox Web UI management |

## Repository Structure
* `docs/` — Architecture notes, IP/VLAN planning conventions (sanitized), and repeatable setup checklists.
* `troubleshooting/` — Structured postmortems covering firmware, storage controller, boot, and routing issues encountered during bare-metal deployment.

## Troubleshooting Case Studies
1. [UEFI Secure Boot & Storage Controller Visibility](troubleshooting/01-uefi-secure-boot-and-nvme-visibility.md)
2. [Linux Kernel & Display Initialization (`nomodeset`)](troubleshooting/02-linux-kernel-display-nomodeset-recovery.md)
3. [Proxmox Bridges & Out-of-Band Routing](troubleshooting/03-proxmox-bridges-and-subnet-routing.md)
