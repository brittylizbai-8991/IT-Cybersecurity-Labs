# Installing VMware Workstation Pro on Windows 11

**Course:** CTI 140: Virtualization Concepts, Carteret Community College | **Spring 2026**   
**Grade:** 100%

## Goal
Install a Type 2 hypervisor on Windows 11 and verify it by creating a virtual machine.

## What I did
| Task | Detail |
|---|---|
| Installed VMware Workstation Pro | Typical setup, run as administrator |
| Removed a conflicting hypervisor | Uninstalled Hyper-V before the install would complete |
| Created a test VM | 2 GB RAM, 2 CPU cores, 20 GB virtual disk |
| Verified the install | Screenshots of the main window and the About dialog |

## Concepts covered
- **Type 2 hypervisor** runs on top of a host OS; **Type 1** (such as VMware ESXi) runs directly on hardware
- **Snapshots** save a VM's state so you can roll back after a mistake
- Virtualization lets several isolated operating systems share one machine

## Challenges and fixes
Hyper-V conflicted with VMware and had to be removed first. The older laptop also made the install slow, so I had to be patient and retry.

## Skills demonstrated
Virtualization • Troubleshooting • Technical documentation
