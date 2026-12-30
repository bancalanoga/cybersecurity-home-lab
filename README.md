# Cybersecurity Home Lab

## Project Overview

This project demonstrates the deployment and configuration of a cybersecurity home lab for hands-on security testing, network analysis, Linux administration, and defensive security exercises.

The lab consists of two virtual machines running within a private virtual network using VMware Workstation Pro.

## Project Objectives

- Deploy and configure Linux virtual machines.
- Establish a private virtual network.
- Configure and verify network connectivity.
- Establish secure remote access using SSH.
- Implement virtual machine snapshots for system recovery.
- Develop a reusable environment for future cybersecurity projects.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| VMware Workstation Pro 26H2 | Virtualisation |
| Kali Linux 2026.4 | Security testing workstation |
| Ubuntu Server 26.04.1 LTS | Target server |
| OpenSSH | Secure remote administration |
| VMware VMnet1 | Host-only networking |

## Virtual Machine Configuration

| Specification | Kali Linux | Ubuntu Server |
|---|---|---|
| RAM | 4 GB | 2 GB |
| CPU | 2 vCPUs | 2 vCPUs |
| Virtual Disk | 80.1 GB | 25 GB |
| IP Address | 192.168.75.130 | 192.168.75.129 |
| Network Mode | Host-only | Host-only |

## Network Architecture

```mermaid
flowchart TD
    A["Windows Host"] --> B["VMware Workstation Pro"]
    B --> C["VMnet1 - Host-only Network<br/>192.168.75.0/24"]
    C --> D["Kali Linux<br/>192.168.75.130"]
    C --> E["Ubuntu Server<br/>192.168.75.129"]
    D <-->|"SSH - TCP 22"| E
```

- Virtual Network: VMnet1
- Network Address: 192.168.75.0/24
- Subnet Mask: 255.255.255.0
- IP Assignment: DHCP
- External Connectivity: No direct internet access

## Skills Demonstrated

- Virtualisation and system provisioning
- Linux system administration
- IPv4 addressing and subnetting
- Virtual network configuration
- SSH remote administration
- Basic system hardening
- Snapshot and recovery management
- Technical documentation

