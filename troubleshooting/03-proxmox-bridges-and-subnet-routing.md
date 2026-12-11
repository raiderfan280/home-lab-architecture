# Case Study 03: Proxmox Bridges & Out-of-Band Routing

## Symptom
The Proxmox VE web interface (`https://<host>:8006`) timed out after initial setup, or guest VMs lost upstream connectivity when moved onto isolated lab segments.

## Root Cause
1. **Management vs. Host NIC Confusion:** Ethernet cabling was connected to the dedicated out-of-band iDRAC port rather than the physical NIC bound to `vmbr0`.
2. **Protocol / Subnet Mismatch:** Accessing the management port over plain `http://` instead of `https://`, or assigning mismatched subnet masks/gateways across `vmbr0` and `vmbr1`, resulted in `169.254.x.x` APIPA addresses or dropped return routes.

## Fix
1. Verified physical link state and moved host network uplinks to the NIC mapped to `vmbr0`, reserving the dedicated management port strictly for iDRAC out-of-band access.
2. Audited `/etc/network/interfaces` to ensure `vmbr0` carried the primary management IP and default gateway while `vmbr1` served isolated internal lab VMs without conflicting default routes.
3. Connected to `https://<proxmox-ip>:8006` and verified ARP/ICMP reachability from the management console.

## Verification
* Confirmed Proxmox Web UI access over HTTPS, verified `ip a` and `ip route` tables on the host, and validated isolated VM traffic routing through the firewall gateway.
