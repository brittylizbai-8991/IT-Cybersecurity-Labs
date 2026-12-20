# Building a Virtualized Network Environment (VirtualBox + NAT Network)

**Course:** CTI 140: Virtualization Concepts, Carteret Community College | **Midterm project, March 2026** | 
**Grade:** 100%

## Hypothesis
Using Oracle VirtualBox, I can configure a NAT Network so virtual machines running different operating systems can communicate with each other using the **ICMP protocol** (ping).

## Environment
| Item | Detail |
|---|---|
| Host | Windows 11 |
| Hypervisor | Oracle VirtualBox (Type 2) |
| Guest VMs | Ubuntu, Linux Mint (Cinnamon), and Windows 11 |
| Network | VirtualBox **NAT Network** shared by all three VMs |

## Procedure (summary)
1. Verified the host met the requirements (64-bit CPU, enough RAM and storage, virtualization enabled)
2. Checked for conflicts with other hypervisors
3. Installed VirtualBox from the official site
4. Created the three VMs (Ubuntu, Linux Mint Cinnamon, Windows 11)
5. Created a NAT Network and attached each VM's network adapter to it
6. Tested connectivity between the VMs with `ping`

## Results
All pings between the three VMs succeeded, confirming the NAT network let Linux and Windows machines communicate.

## What I learned
- How NAT networks let VMs reach each other and the internet
- How to verify connectivity with ICMP
- [Your own takeaway, in one sentence]

## Skills demonstrated
Virtualization • Network configuration • Troubleshooting • Technical writing
