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


## Implementation and Verification

### 1. Kali Linux Configuration

I imported a prebuilt Kali Linux virtual machine into VMware Workstation Pro and configured its hardware resources with 4 GB of RAM and 2 virtual CPUs.

![Kali Hardware Configuration](screenshots/01-kali-hardware-configuration.png)

I verified the operating system, network interface and memory allocation using Linux terminal commands.

![Kali System Verification](screenshots/02-kali-system-verification.png)

[Additional OS verification](screenshots/02a-kali-os-verification.png)

### 2. Ubuntu Server Deployment

I installed Ubuntu Server using an ISO image and configured LVM storage, an administrative user account and OpenSSH for remote administration.

The server configuration was verified using the following commands:

- `hostnamectl`
- `ip -br addr`
- `free -h`
- `lsblk`
- `systemctl status ssh`

![Ubuntu Server Verification](screenshots/03-ubuntu-system-verification.png)

### 3. Private Network Configuration

Both virtual machines initially used NAT networking for installation and updates. They were subsequently connected to the VMware VMnet1 host-only network to provide a controlled testing environment.

![Virtual Network Configuration](screenshots/04-virtual-network-configuration.png)

Both machines successfully received IPv4 addresses through DHCP.

- [Ubuntu Server IP configuration](screenshots/08-ubuntu-host-only-ip.png)
- [Kali Linux IP configuration](screenshots/09-kali-host-only-ip.png)

### 4. Network Connectivity and SSH Testing

I verified that Kali Linux could not reach the external IP address 8.8.8.8 after switching to host-only networking.

I then established a successful SSH connection from Kali Linux to Ubuntu Server using:

`ssh labadmin@192.168.75.129`

This demonstrated remote server administration over TCP port 22 within the private lab network.

![Network and SSH Verification](screenshots/05-network-connectivity-and-ssh.png)

### 5. Snapshot and Recovery Configuration

I created clean baseline snapshots for both virtual machines to provide recovery points before conducting future cybersecurity experiments.

**Kali Linux Snapshot**

![Kali Snapshot](screenshots/06-kali-baseline-snapshot.png)

**Ubuntu Server Snapshot**

![Ubuntu Snapshot](screenshots/07-ubuntu-baseline-snapshot.png)

## Lessons Learned

Through this project, I gained practical experience in:

- Provisioning virtual machines and allocating hardware resources.
- Understanding the differences between NAT, bridged and host-only networking.
- Configuring and verifying Linux network interfaces.
- Establishing encrypted remote access using SSH.
- Creating recovery points before security testing.

## Future Improvements

- Configure SSH key-based authentication.
- Implement firewall rules using UFW.
- Perform network traffic analysis using Wireshark.
- Conduct authorised network vulnerability assessments.
- Deploy a security monitoring platform such as Wazuh.


## Skills Demonstrated

- Virtualisation and system provisioning
- Linux system administration
- IPv4 addressing and subnetting
- Virtual network configuration
- SSH remote administration
- Basic system hardening
- Snapshot and recovery management
- Technical documentation

