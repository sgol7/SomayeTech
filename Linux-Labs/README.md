# Ubuntu Linux Administration – System Information and Basic Commands

## Overview

This project documents hands-on practice with Ubuntu Linux, focusing on system identification, hardware and network information, and disk space management.

The exercises were performed in a virtual machine as part of my Linux administration and command-line learning.

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Ubuntu Linux |
| Environment | Virtual Machine |
| Shell | Bash |
| Interface | Command Line |

## Commands Demonstrated

### 1. Operating System Information

```bash
cat /etc/os-release
```
Displays detailed information about the installed Linux distribution, including its name and version.

### 2. Kernel Version

```bash
uname -r
```
Displays the currently running Linux kernel version.

### 3. Hostname and System Information

```bash
hostnamectl
```
Displays the system hostname and operating system information.

### 4. Network Interface Information

```bash
ip -br a
```
Displays a brief overview of network interfaces and their IP addresses.

### 5. Disk Space Usage

```bash
df -h
```
Displays filesystem disk space usage in a human-readable format.

## Screenshots

### Operating System Information

![Ubuntu OS Information](screenshots/01-ubuntu-os-information.png)

### Linux System Commands

![Ubuntu Linux Commands](screenshots/02-linux-commands.png)

## Skills Demonstrated

- Linux command-line navigation and administration
- Operating system and kernel identification
- Hostname and system information management
- Basic network interface inspection
- Disk space monitoring
- Working with Ubuntu Linux in a virtualized environment

## Notes

This project is part of my hands-on Linux learning portfolio. The commands were executed in an Ubuntu virtual machine for practical learning and documentation purposes.
