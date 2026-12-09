# DC01 — Windows Server Deployment

## Objective

Deploy a Windows Server virtual machine on the Servers segment to serve as the lab's domain controller, DNS server, and DHCP server, and verify connectivity through pfSense.

## Virtual Machine Specifications

| Component | Configuration |
|---|---|
| VM Name | DC01 |
| Hypervisor | VMware Workstation Pro |
| Operating System | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| Firmware | UEFI with Secure Boot |
| Virtual TPM | Enabled (TPM files encrypted) |
| Processors | 1 processor, 2 cores |
| Memory | 4 GB |
| Virtual Disk | 80 GB, single file, dynamically allocated |
| Network | VMnet2 (Servers) |
| Removed Hardware | Sound card, printer |

## Deployment Procedure

1. Downloaded the Windows Server 2025 Evaluation ISO from the Microsoft Evaluation Center.
2. Created a custom VM and selected **"I will install the operating system later."**
3. Configured UEFI firmware with Secure Boot and encrypted only the files required for the virtual TPM.
4. Connected the network adapter to **VMnet2** and attached the installation ISO.
5. Installed **Windows Server 2025 Standard Evaluation (Desktop Experience)** without a product key.
6. Set the local Administrator password.
7. Installed VMware Tools.
8. Renamed the computer to **DC01** and restarted.

## Network Configuration

| Setting | Value |
|---|---|
| Hostname | DC01 |
| IPv4 Address | 192.168.10.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.10.1 (pfSense) |
| Preferred DNS | 192.168.10.1 (temporary) |
| IP Assignment | Static |

## Verification

| Test | Command | Result | Confirms |
|---|---|---|---|
| Gateway | `ping 192.168.10.1` | Replies received | DC01 can reach pfSense |
| Internet | `ping 8.8.8.8` | Replies received | Outbound NAT through pfSense works |
| Name resolution | `ping google.com` | Resolved and replied | DNS through pfSense works |

![DC01 connectivity tests](../images/dc01-connectivity.png)

## Troubleshooting

**Issue:** The USB controller was accidentally removed during hardware customization.
**Resolution:** Re-added it through **Customize Hardware → Add → USB Controller** before installation.

## Design Decisions

- **Easy Install skipped** so each installation step could be performed and understood manually.
- **Desktop Experience** provides a graphical interface for learning Server Manager and other administrative tools.
- **Virtual TPM with Secure Boot** reflects modern Windows security requirements. Only TPM-related files were encrypted to limit the performance impact.
- **Static IP addressing** gives the domain controller a consistent address that clients and services can rely on.
- **DNS temporarily set to pfSense** to provide name resolution before Active Directory DNS is installed. It will be changed to DC01 itself after promotion.

## Lessons Learned

- A device's default gateway must be on its own network. For the Servers segment, that is pfSense's 192.168.10.1 interface.
- Successful pings to the gateway, a public IP, and a domain name test three separate layers: local connectivity, routing/NAT, and DNS.
- Secure Boot verifies the digital signatures of boot components, protecting against bootkits.
- VMware requires encryption to store a virtual TPM's secrets.

## Result

DC01 is deployed on the Servers segment with a static IP address and confirmed internet access through pfSense, ready for Active Directory Domain Services installation.