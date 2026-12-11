# Device Configuration & Baseline Setup

## Overview
This document outlines the baseline configuration standards for hosts, hypervisors, network appliances, and lab nodes in this environment.

## Host & Hypervisor Configuration
- **Role & OS Baseline:** Verify bare-metal OS installation, kernel/patch currency, hostname conventions, and NTP time synchronization before deploying workloads.
- **CPU, Memory & Storage:** Confirm allocated resources match host capacity limits, verify disk health/partition layout, and separate OS/system storage from VM/container or lab data where applicable.
- **Management & Console Access:** Enable out-of-band or local console access as needed, restrict administrative interfaces to trusted management segments, and enforce key-based or strong authentication.

## Network & Firewall Baseline
- **Addressing & Segmentation:** Assign static IPs or DHCP reservations consistently, document VLANs/subnets, and keep management, lab, and general traffic clearly separated.
- **Switching & Routing:** Verify trunk/access port assignments, link speeds, and default gateway/route reachability across switches and firewall interfaces.
- **Firewall & Access Rules:** Apply least-privilege ingress/egress rules, verify required administrative/service ports (such as SSH, web UIs, or remote management), and confirm NAT/routing behavior.

## Lab & Workload Services
- **Container / VM / Lab Nodes:** Document installed runtimes, service bindings, and resource limits so workloads do not starve host OS stability.
- **Verification Checklist:**
  - [ ] Hostname, IP address, subnet mask, and gateway verified
  - [ ] DNS resolution and outbound/inter-VLAN routing tested
  - [ ] Administrative access and firewall rules confirmed
  - [ ] Key services running and set to start cleanly on boot