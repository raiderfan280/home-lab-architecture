# Device Configuration Baseline

## Gateway & Cascaded Routing (AT&T)
- **Private LAN Subnet:** Gateway address `192.168.1.254`, subnet mask `255.255.255.0`.
- **DHCP Server:** Enabled (`192.168.1.64`–`192.168.1.253`, 1-day lease).
- **IP Passthrough:** Allocation Mode set to `Passthrough`, Passthrough Mode set to `DHCPS-dynamic`, and Passthrough DHCP Lease set to `0:0:10:0`.
- **Cascaded Router:** Enabled with Cascaded Router Address `192.168.1.210`, Network Address `192.168.100.0`, and Subnet Mask `255.255.255.0`.

## WatchGuard Firebox T40 Configuration
- **Web UI Management:** `https://192.168.100.1:8080`
- **External Interface:** Configured as `External` in `Static IP` mode at `192.168.1.210 / 24` with gateway `192.168.1.254`.
- **SNAT (`Proxmox`):** Static NAT mapping `External -> 192.168.100.2`.
- **Firewall Policies (Fireware Web UI):**
  1. `FTP-proxy` (`Any-Trusted, Any-Optional` -> `Any-External`)
  2. `HTTP-proxy` (`Any-Trusted, Any-Optional` -> `Any-External`)
  3. `HTTPS-proxy` (`Any-Trusted, Any-Optional` -> `Any-External`)
  4. `Allow-OpenWebUI` (`Any-Trusted`, `10.0.0.171`, `10.0.0.32`, `192.168.1.84` -> `10.0.0.210 -> 10.0.1.50`)
  5. `RDP` (`Any-Trusted`, `10.0.0.171`, `10.0.0.32` -> `External -> 10.0.1.34`)
  6. `WatchGuard Cert` (`WG-Cert-Portal`, `Any-Trusted, Any-Optional` -> `Firebox`)
  7. `ProxMox Server` (`ProxMox Server`, TCP `8006`, from `10.0.0.32`, `10.0.0.171`, `192.168.1.84`, `192.168.1.224` -> `Proxmox (SNAT)` `External -> 192.168.100.2`, with Intrusion Prevention and Tor exit node blocking enabled)
  8. `WatchGuard Web` (`WG-Fireware-XTM-WebUI`, `Any-Trusted, Any-Optional`, `10.0.0.32`, `10.0.0.171` -> `Firebox`)
  9. `DNS` (`Any-Trusted, Any-Optional` -> `Any-External`)
  10. `Ping` (`Any-Trusted, Any-Optional` -> `Any`)
  11. `WatchGuard` (`WG-Firebox-Mgmt`, `Any-Trusted, Any-Optional` -> `Firebox`)
  12. `Outgoing` (`TCP-UDP`, `Any-Trusted, Any-Optional` -> `Any-External`)
- **Unlicensed / Lab Mode Notes:** Without an active feature key, outbound access is restricted to a single connection/client unless managed via **Static MAC/IP Address Binding** under the Trusted interface advanced settings; core stateful packet inspection, NAT, and routing remain usable while WebBlocker behavior should be checked when a license is expired.

## Hypervisor, Bare-Metal & Lab Hosts
- **Proxmox VE Host (Dell PowerEdge T140 / `twisted`):** Installed bare-metal as the main OS with 16 GB RAM, using Linux bridge `vmbr0` and keeping dedicated out-of-band management (iDRAC) separated from host bridge traffic.
- **Switching & Workloads:** Managed switching (Aruba) for network segmentation/VLANs and IP assignments, alongside lab hosts/VMs such as Kali Linux, local Ollama/OpenWebUI workloads, and endpoint clients.