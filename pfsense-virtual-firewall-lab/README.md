
# pfSense Virtual Firewall Lab

**Course:** Virtualization Concepts (CTI 140), Carteret Community College, Spring 2026
**Hypervisor:** [VirtualBox / VMware Workstation Pro / Hyper-V]

## Goal
Use a Type 2 hypervisor to build a virtual machine running **pfSense**, an open-source firewall, and explore its core security features.

## Lab environment
| Setting | Value |
|---|---|
| VM name | pfSense Firewall |
| CPU / RAM / Disk | 2 cores / 2 GB / 20 GB (dynamically allocated) |
| Network adapters | Adapter 1: NAT (WAN, internet) • Adapter 2: Internal/Host-only (LAN simulation) |
| Install media | pfSense Community Edition ISO |

## What I did
| Step | Result |
|---|---|
| Installed hypervisor and created the VM | 
| Installed pfSense; assigned WAN and LAN interfaces | 
| Logged in to the web GUI; reviewed the dashboard |
| Updated the system | 
| Wrote a firewall rule: block incoming WAN traffic except HTTPS (443) | 
| Configured DHCP on the LAN and a static IP assignment | 
| Generated test traffic (ping) and reviewed firewall logs |
| Explored an advanced feature: Snort intrusion detection | 

## Key concepts
- **Isolation & resource allocation:** the firewall runs in its own VM, with CPU/RAM carved out of the host
- **Firewall rules:** default-deny thinking, and allowing only what's needed (HTTPS)
- **Logging:** the logs show what the firewall allowed or blocked
- **Type 1 vs. Type 2 hypervisors:** A Type 1 (bare-metal) hypervisor runs directly on the physical hardware without an underlying operating system for maximum performance and security, whereas a Type 2 (hosted) hypervisor runs as a software application on top of an existing host operating system.

## Challenges & fixes
- [FILL OUT WITH ISSUES Such As.. Hyper-V conflict, slow laptop, adapter setup.]

## Skills demonstrated
Virtualization • Firewall configuration • DHCP • Log analysis • Technical documentation
