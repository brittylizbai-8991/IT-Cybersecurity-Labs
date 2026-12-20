# Healthcare Virtualization Migration & Consolidation Plan (HIPAA-Aligned)

**Course:** CTI 140: Virtualization Concepts, Carteret Community College | **Spring 2026**  
**Grade:** 100%  
**Type:** Design and planning report (VMware vSphere, ESXi, vCenter Server)

## The problem
A mid-sized doctor's office ran **five physical Dell PowerEdge servers**, each with a single job and no redundancy. A failure could halt patient care, the servers wasted power and cooling, and the setup lacked the encryption, access controls, and audit logging that HIPAA expects.

| Server | Role |
|---|---|
| Main application/database | EHR and clinical applications |
| Domain Controller 1 and 2 | Active Directory |
| Backup/recovery | Data protection |
| File server | Shared documents |

## The solution
Consolidate onto **two to three VMware ESXi hosts managed by vCenter Server**, using **VMware vSphere**. I compared it with Hyper-V, Proxmox, and KVM/oVirt, and chose vSphere for hardware certification, ease of management, built-in high availability, HIPAA support, and readiness for virtual desktops (VDI).

## Migration plan (physical-to-virtual)
Servers move in order of risk, with a rollback option at every step. The physical machine stays intact until the VM has run in production for 48+ hours.

| Order | Server | Why |
|---|---|---|
| 1 | File server | Lowest risk |
| 2 | Backup server | Low operational impact |
| 3 | Domain Controller 1 | Moderate risk; DC2 keeps Active Directory available |
| 4 | Domain Controller 2 | Moved after DC1 is stable for 48+ hours |
| 5 | EHR server | Highest risk; migrated last with full validation |

## Design highlights
| Area | Design |
|---|---|
| High availability | vSphere HA, vMotion, DRS, maintenance mode, N+1 capacity |
| Storage | Compared SAN, NAS, and vSAN; recommended **vSAN** |
| Network | Distributed switches separating management, vMotion, vSAN, and production traffic; **VLAN segmentation** isolating EHR traffic; virtual firewall |
| Redundancy | Dual power supplies, NIC teaming, multiple uplinks, RAID |
| Future growth | VMware Horizon VDI, GPU support for clinical imaging apps |

## HIPAA safeguards
| Safeguard | How it's addressed |
|---|---|
| Encryption | AES-256 VM encryption, encrypted vMotion, encrypted backups |
| Access control | Role-based access control in vCenter, Active Directory integration, MFA |
| Audit | vCenter event logs, syslog forwarding to a SIEM, EHR VM audit trail |

## What I learned
- How virtualization reduces cost and single points of failure
- Why migrations are ordered by risk and need rollback plans
- How security and compliance requirements shape infrastructure design
- [Add one takeaway in your own words]

## Skills demonstrated
Virtualization • VMware vSphere design • High availability • HIPAA technical safeguards • Network segmentation • Technical writing

*This is a design and planning project, not a live deployment.*
