# VMware Virtual Network Configuration

## Objective

Create isolated virtual networks in VMware Workstation Pro to represent each segment of the lab's network design.

## Network Layout

| VMnet | Type | Segment | Subnet | Gateway |
|---|---|---|---|---|
| VMnet8 | NAT | WAN | VMware default | — |
| VMnet2 | Host-only | Servers | 192.168.10.0/24 | 192.168.10.1 (pfSense) |
| VMnet3 | Host-only | Users | 192.168.20.0/24 | 192.168.20.1 (pfSense) |
| VMnet4 | Host-only | Security | 192.168.30.0/24 | 192.168.30.1 (pfSense) |

## Implementation

1. Opened **Edit → Virtual Network Editor** and selected **Change Settings**.
2. Added VMnet2, VMnet3, and VMnet4.
3. Configured each as **Host-only**.
4. Disabled **Connect a host virtual adapter to this network**.
5. Disabled **Use local DHCP service**.
6. Assigned each network its subnet and the mask 255.255.255.0.
7. Applied the configuration.

![Virtual Network Editor](../images/vmware-virtual-networks.png)

## Design Decisions

- **Host-only networks:** Host-only networks keep each segment isolated, so pfSense is the only path between segments and the internet.
- **VMware DHCP disabled:** I want to use my own lab's infrastructure to hanbdle DHCP.
- **Host virtual adapters disabled:** Isolates environments making everything go through pfSense.
- **192.168.10/20/30 addressing:** Just because it is easier to read.

## Security Considerations

- Each segment is an isolated host-only network, separating servers, users, and security tools.
- pfSense is the only path between segments and to the internet, so all traffic is subject to firewall rules and can be logged.
- The host has no adapter on any segment, which keeps it isolated from attack simulations and prevents firewall bypass.

## Result

Three isolated host-only networks were created for the Servers, Users, and Security segments. Combined with VMware's default NAT network (VMnet8) for WAN access, they provide the foundation for pfSense to route and filter all lab traffic.