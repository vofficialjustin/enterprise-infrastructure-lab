# Enterprise Infrastructure Lab

## Overview

A hands-on home lab that simulates a segmented small-business network. The project covers building and administering enterprise infrastructure, then securing it: collecting logs, detecting simulated attacks, and documenting incident response the way a SOC analyst would.

## Project Objectives

- Design a segmented network with firewall-controlled traffic between zones.
- Deploy and administer Windows Server and Active Directory.
- Implement centralized identity and access management.
- Harden systems using Group Policy and security baselines.
- Centralize log collection and analysis with a SIEM.
- Simulate common attacks and detect them, mapped to MITRE ATT&CK.
- Write incident reports documenting detection, analysis, and remediation.
- Maintain technical documentation and configuration records.

## Host System

| Component | Specification |
|---|---|
| Operating System | Windows 11 Pro |
| Processor | AMD Ryzen 7 5800X |
| CPU Cores / Threads | 8 / 16 |
| Memory | 32 GB RAM |
| Storage | 930 GB |
| Hypervisor | VMware Workstation Pro |

## Network Design

| Segment | Subnet | Purpose |
|---|---|---|
| WAN | VMware NAT | Internet access via pfSense |
| Servers | 192.168.10.0/24 | Domain controller, file server |
| Users | 192.168.20.0/24 | Employee workstations |
| Security | 192.168.30.0/24 | SIEM and attack simulation |

Full design: Diagram in progress

## Virtual Infrastructure

| Host | Operating System | IP Address | Role | Status |
|---|---|---|---|---|
| FW01 | pfSense | .10.1 / .20.1 / .30.1 | Firewall, router | Planned |
| DC01 | Windows Server 2025 | 192.168.10.10 | AD DS, DNS, DHCP | Planned |
| FS01 | Windows Server 2025 | 192.168.10.11 | File server | Planned |
| WS01 | Windows 11 | DHCP | Workstation | Planned |
| SPLUNK01 | Ubuntu Server | 192.168.30.10 | Splunk SIEM | Planned |
| KALI01 | Kali Linux | 192.168.30.20 | Attack simulation | Planned |

## Technologies

- VMware Workstation Pro
- pfSense
- Windows Server 2025, Windows 11
- Active Directory Domain Services, DNS, DHCP, Group Policy
- Splunk Enterprise (Free license), Splunk Universal Forwarder, Sysmon
- Kali Linux, Atomic Red Team, MITRE ATT&CK
- PowerShell, Git and GitHub

## Project Roadmap

### Phase 1 — Virtualization and Network Foundation
- [x] Install VMware Workstation Pro
- [x] Create virtual networks for each segment
- [x] Deploy pfSense and configure interfaces
- [x] Configure NAT for internet access
- [ ] Configure inter-segment firewall rules

### Phase 2 — Active Directory and DNS
- [x] Deploy DC01 with static IPv4 addressing
- [ ] Install AD DS and deploy the forest
- [ ] Verify forward, SRV, and reverse DNS resolution

### Phase 3 — Identity and Access Management
- [ ] Create organizational units
- [ ] Create domain users and security groups
- [ ] Join a Windows client to the domain
- [ ] Test domain authentication

### Phase 4 — Services and Hardening
- [ ] Deploy DHCP with relay through pfSense
- [ ] Configure file services and permissions
- [ ] Apply Group Policy security baselines
- [ ] Configure password and account lockout policies

### Phase 5 — Logging and Monitoring
- [ ] Deploy Splunk server
- [ ] Install Sysmon and Splunk Universal Forwarders
- [ ] Verify log ingestion and build dashboards

### Phase 6 — Attack Simulation and Detection
- [ ] Deploy Kali Linux
- [ ] Simulate reconnaissance, brute-force, and password spraying attacks
- [ ] Run Atomic Red Team tests
- [ ] Investigate activity in Splunk and map to MITRE ATT&CK

### Phase 7 — Reporting and Recovery
- [ ] Write incident reports
- [ ] Implement backup and recovery procedures
- [ ] Automate administrative tasks with PowerShell

## Documentation

Technical documentation is organized within the `docs/` directory.

## Project Status

In active development. Components are deployed, tested, and documented incrementally.