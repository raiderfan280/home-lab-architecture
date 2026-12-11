# Network Topology & Segmentation Overview

## Design Principles
* **Upstream Isolation:** Lab networks are logically separated from household/everyday traffic behind the WatchGuard Firebox T40 so experimental configurations and dropped packets do not impact daily connectivity.
* **Out-of-Band vs. In-Band Separation:** Server management interfaces (Dell iDRAC) are kept distinct from hypervisor virtual bridges (`vmbr0` / `vmbr1`).
* **Sanitized Addressing Convention:** All examples in this repository use RFC 5737 documentation ranges (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`) rather than live local addresses.

## Logical Zones

| Zone / Bridge | Example Documentation Subnet | Purpose |
| :--- | :--- | :--- |
| **Management / Upstream (`vmbr0`)** | `192.0.2.0/24` | Hypervisor management UI (`:8006`), administrative SSH/SCP console access, controlled updates |
| **Isolated Lab LAN (`vmbr1`)** | `198.51.100.0/24` | Internal VMs/LXCs, SIEM/log ingestion, Windows/Linux targets, firewall policy testing |
| **Analyst / Attack Segment** | `203.0.113.0/24` | Bare-metal Kali Linux reconnaissance, packet capture (`tcpdump`/Wireshark), east-west traffic testing |

## Traffic Flow Summary
1. **North-South Traffic:** Lab nodes route through the Aruba switch to the WatchGuard Firebox T40, where explicit firewall policies govern outbound access and inter-zone communication.
2. **East-West Traffic:** Virtual machines bound to `vmbr1` communicate inside the isolated lab segment or traverse the firewall gateway depending on test scenario requirements.
