# Troubleshooting & Issue Resolution Guide

## Standard Diagnostic Workflow
1. **Reproduce & Scope:** Confirm the exact symptom, affected device or service, and whether the issue is isolated to one client/interface or affects multiple targets.
2. **Check Layer by Layer:** Move systematically from physical link, power, and boot/firmware state to IP/routing/DNS, then to firewall and application/service status.
3. **Inspect Logs & State:** Review system logs, service status, interface counters, and recent configuration changes before making invasive edits.
4. **Apply & Validate One Change at a Time:** Test the fix thoroughly and verify that dependent services remain healthy.
5. **Document the Root Cause:** Record what failed, why it happened, and the exact steps that resolved it.

## Common Issue Categories

### Boot, Firmware & Storage
- **Symptoms:** System fails to POST/boot, drops to firmware/UEFI or bootloader prompt, or cannot detect target drives.
- **Checks:** Verify boot order and UEFI/BIOS settings, inspect storage controller mode and physical cable/drive connections, and check kernel/bootloader parameters if display or initialization hangs.
- **Resolution Notes:** Document exact firmware settings changed, drive/controller adjustments made, and boot verification results.

### Networking, IP & Routing
- **Symptoms:** Device cannot reach local peers, gateway, management UI, or external network, or experiences intermittent drops.
- **Checks:** Confirm physical link status and switch port/VLAN assignment, verify IP configuration (DHCP lease vs. static IP, subnet, gateway, DNS), and test connectivity (`ping`, route table, firewall rules).
- **Resolution Notes:** Record interface or VLAN corrections, address conflicts resolved, and rule adjustments applied.

### Remote Access, Firewall & Services
- **Symptoms:** Connection refused, timed out, or blocked when reaching management ports, shells, or lab services.
- **Checks:** Confirm the target service is active and listening on the expected IP and port, check host/network firewall profiles and rules, and verify credentials/keys/permissions.
- **Resolution Notes:** Capture exact service, port, or firewall changes required to restore access safely.

## Postmortem Entry Template
- **Date:** YYYY-MM-DD
- **Affected Component:**
- **Symptom:**
- **Root Cause:**
- **Resolution Steps:**
- **Prevention / Follow-Up:**