# Case Study 01: UEFI Secure Boot & Storage Controller Visibility

## Symptom
During bare-metal installation across enterprise laptops and servers, bootable USB media either failed UEFI signature checks or booted into the OS installer without detecting internal NVMe/RAID storage volumes.

## Root Cause
1. **Boot Verification:** Default UEFI Secure Boot and vendor security policies blocked third-party multi-boot media (such as Ventoy) or legacy-formatted installers.
2. **Storage Controller Mode:** Factory RAID / Intel RST controller modes hid raw NVMe block devices (`nvme0n1`) from Linux installers and required explicit storage drivers in Windows/PE recovery environments.

## Fix
1. Accessed firmware setup (`F1`/`F2`/`Novo` menu), verified UEFI boot mode, and disabled Secure Boot (or enrolled required keys) to permit verified diagnostic and OS installation media.
2. Switched laptop storage controllers from **RAID / Intel RST** to **AHCI** mode so the kernel enumerated internal NVMe drives natively.
3. On server hardware utilizing Dell PERC controllers, extracted the required `.inf`/`.sys`/`.cat` driver package and loaded it via Device Manager inside the recovery environment to expose the virtual disk.

## Verification
* Confirmed block device visibility using `lsblk` in Linux installers and Disk Management / `diskpart` in PE environments.
* Completed clean OS/hypervisor installations and verified persistent boot entries in the UEFI boot order.
