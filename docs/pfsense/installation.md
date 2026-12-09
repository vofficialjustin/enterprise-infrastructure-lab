# FW01 — pfSense Installation and Interface Configuration

## Objective

Deploy pfSense Community Edition as the lab's firewall and router, connecting the WAN to VMware's NAT network and providing a gateway for each internal segment.

## Virtual Machine Specifications

| Component | Configuration |
|---|---|
| VM Name | FW01 |
| Hypervisor | VMware Workstation Pro |
| Guest OS Type | FreeBSD 64-bit |
| Firmware | BIOS |
| Processors | 1 processor, 2 cores |
| Memory | 2 GB |
| Virtual Disk | 20 GB, single file |
| Software | pfSense CE 2.9.2-RELEASE (Netgate Installer v1.2) |
| Removed Hardware | Sound card, USB controller |

## Network Adapters

| Adapter | VMware Network | pfSense Interface | Name | IP Address |
|---|---|---|---|---|
| 1 | VMnet8 (NAT) | em0 | WAN | DHCP (192.168.127.128/24) |
| 2 | VMnet2 | em1 | LAN (Servers) | 192.168.10.1/24 |
| 3 | VMnet3 | em2 | OPT1 (Users) | 192.168.20.1/24 |
| 4 | VMnet4 | em3 | OPT2 (Security) | 192.168.30.1/24 |

## Installation Procedure

1. Downloaded the Netgate Installer ISO from the Netgate Store at no cost.
2. Created the FW01 VM with four network adapters mapped to VMnet8, VMnet2, VMnet3, and VMnet4.
3. Booted the installer and accepted the copyright and distribution notice.
4. Configured **WAN (em0)** as a **DHCP client** to receive an address from VMware's NAT network.
5. Configured **LAN (em1)** with the static address **192.168.10.1/24** and **disabled the LAN DHCP server**.
6. Confirmed the interface assignment (LAN = em1, WAN = em0).
7. Passed the subscription check and selected **Install CE**.
8. Selected the **ZFS** file system with a **GPT** partition scheme on the 20 GB disk.
9. Selected the current stable CE release and completed the installation.
10. Disconnected the installer ISO and reset the VM to boot into pfSense.

## Post-Installation Configuration

1. Used console option **1 (Assign Interfaces)** to assign em2 as OPT1 and em3 as OPT2. No VLANs were configured.
2. Used console option **2 (Set interface(s) IP address)** to assign:
   - OPT1: 192.168.20.1/24
   - OPT2: 192.168.30.1/24
3. For both interfaces: no upstream gateway, no IPv6, DHCP server disabled.

![pfSense console](../images/pfsense-console-interfaces.png)

## Verification

- The pfSense console displayed all four interfaces with the expected IP addresses.
- WAN received an IP address from VMware's NAT network via DHCP.
- The installer successfully reached Netgate's servers over the WAN, confirming internet access.
- <!-- Add your ping result: console option 7 → 8.8.8.8 -->

## Troubleshooting

**Issue:** WAN interface mode was set to STATIC, then PPPoE, instead of DHCP.
**Cause:** Selecting **Interface Mode** cycles through DHCP → STATIC → PPPoE on each press.
**Resolution:** Pressed Enter on Interface Mode until **DHCP (client)** was displayed before continuing.

**Issue:** The installer prompted to restart the installation after the WAN setup.
**Resolution:** Restarted the installer and repeated the steps, confirming DHCP was selected for WAN.

**Issue:** After installation, the Reboot option opened a shell, and the `reboot` command returned "Device not configured."
**Cause:** The installer's live environment became unstable after writing pfSense to disk.
**Resolution:** Disconnected the ISO in VMware and performed a VM reset, which booted the installed system successfully.

## Design Decisions

- **pfSense CE** is a free, open-source firewall widely used in small businesses, providing routing, firewalling, and NAT in one system.
- **DHCP on WAN** lets VMware's NAT network supply the upstream address, similar to how a business firewall receives an address from an ISP.
- **DHCP disabled on all internal interfaces**, because DC01 will provide DHCP for the Users segment through a DHCP relay.
- **No gateway on internal interfaces**, because pfSense *is* the gateway for each segment and reaches the internet through WAN.
- **Sound and USB removed** to reduce unnecessary hardware on a security device.

## Lessons Learned

- pfSense acts as a router, firewall, and NAT device, connecting multiple networks through separate interfaces.
- Each internal segment uses pfSense's interface IP as its default gateway.
- Unassigned interfaces appear as "down" until they are assigned and configured.
- MAC addresses can be used to match pfSense interfaces (em0–em3) to VMware network adapters.
- The pfSense web interface is only reachable from the LAN by default, so a VM on the Servers segment is required for further configuration.

## Result

FW01 is running pfSense CE with WAN connectivity and gateway interfaces for the Servers, Users, and Security segments, ready for firewall rule configuration through the web interface.