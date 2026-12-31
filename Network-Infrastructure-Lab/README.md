# Network Infrastructure & Routing

## Overview

This project covers foundational computer networking concepts and introductory practical experience with network configuration and routing. It focuses on IP addressing, subnetting, Cisco networking, VyOS router configuration, and basic network troubleshooting.

The topics were explored through academic networking labs and hands-on exercises using Cisco networking environments and VyOS virtual routers.

## 1. IP Addressing & Subnetting

IP addressing is an essential part of computer networking. It allows devices to be identified and communicate within local and remote networks.

### Topics Covered
- **IPv4 Addressing:** Understanding IPv4 address structure and the difference between private and public IP addresses.
- **Subnet Masks:** Understanding how subnet masks identify the network and host portions of an IP address.
- **CIDR Notation:** Working with network prefixes such as `/24`, `/25`, and `/26`.
- **Network and Broadcast Addresses:** Identifying network addresses, broadcast addresses, and usable host ranges.

### Potential Projects
- Designing an IP addressing plan for a small office network.
- Dividing an IP network into multiple subnets.
- Calculating subnet ranges for different departments.
- Applying CIDR notation to network design scenarios.

## 2. Cisco Networking

Cisco networking introduces the configuration and management of network devices through the Cisco IOS command-line interface (CLI).

### Topics Covered
- **Cisco IOS CLI Basics:** Navigating the command-line interface and using basic operational and configuration commands.
- **Router Interface Configuration:** Assigning IP addresses to router interfaces and checking interface status.
- **Basic Routing:** Understanding routing tables, directly connected networks, and static routes.

### Example Commands

```bash
enable
configure terminal
show ip interface brief
show running-config
show ip route
```

### Potential Projects
- Building a small LAN using Cisco Packet Tracer.
- Configuring router interfaces for multiple networks.
- Connecting separate LANs through a router.
- Implementing static routing between networks.

## 3. VyOS Router Configuration

VyOS is a software-based network operating system that provides routing and other network services through a command-line interface. It can be deployed in virtual environments to practise network configuration without requiring physical router hardware.

### Topics Covered
- **Network Interfaces:** Configuring interfaces, assigning IP addresses, and checking interface status.
- **Static Routing:** Configuring routes to direct traffic between different networks.
- **NAT Configuration:** Understanding Network Address Translation and how private IP addresses communicate with external networks.

### Example Commands

```bash
show interfaces
show ip route

configure
set interfaces ethernet eth0 address 192.168.10.1/24
commit
save
```

### Potential Projects
- Building a virtual router using VyOS.
- Connecting multiple virtual networks.
- Configuring static routes between subnets.
- Implementing Source NAT and Destination NAT.
- Comparing basic routing configurations in VyOS and Cisco IOS.

## 4. Network Troubleshooting

Network troubleshooting involves identifying and investigating connectivity problems to determine their causes and possible solutions.

### Topics Covered
- **Ping:** Testing connectivity between devices and checking response times.
- **Traceroute:** Identifying the network path packets follow to reach a destination.
- **IP Connectivity Testing:** Checking IP configurations, default gateways, and communication between network devices.
- **DNS Diagnostics:** Using basic commands to investigate name-resolution issues.

### Example Commands

```powershell
ipconfig /all
ping 192.168.1.1
tracert 8.8.8.8
nslookup google.com
```

### Potential Projects
- Diagnosing incorrect IP configurations.
- Investigating default gateway and routing problems.
- Troubleshooting DNS resolution.
- Testing connectivity between different subnets.
- Analysing packet paths across multiple networks.

## Skills & Technologies

- IPv4 Addressing
- Subnet Masks and CIDR
- Subnetting Fundamentals
- Cisco IOS CLI
- Router Interface Configuration
- Basic Routing and Static Routes
- VyOS
- Network Address Translation (NAT)
- Network Troubleshooting
- Ping, Traceroute, and Nslookup

## Future Development

This section is intended to grow through more advanced networking exercises and practical projects.

Potential future topics include:

- VLAN Configuration
- Inter-VLAN Routing
- Dynamic Routing Protocols (OSPF and EIGRP)
- Access Control Lists (ACLs)
- Firewall Configuration and Network Security
- Advanced Cisco and VyOS Lab Scenarios

## Conclusion

This project provides a foundation in networking concepts and router configuration. It brings together IP addressing, subnetting, routing, and troubleshooting knowledge while creating a starting point for more advanced networking projects.
