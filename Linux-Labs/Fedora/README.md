# Fedora Linux 45 – System Administration Lab

## Project Overview

This project documents a hands-on Linux administration lab using **Fedora Linux 45 Workstation** running in VMware Workstation.

The lab focuses on package management, system and service administration, web server deployment, and web-based system monitoring.

It also provides a practical comparison between Fedora and Ubuntu Linux, with an emphasis on their package management systems and administration tools.

## Lab Environment

| Component | Configuration |
|---|---|
| Operating System | Fedora Linux 45 Workstation |
| Virtualization | VMware Workstation |
| CPU | 2 vCPUs |
| Memory | 4 GB RAM |
| Virtual Disk | 40 GB |
| Network | NAT |
| Package Manager | DNF |
| Service Manager | systemd |

## Project Objectives

- Install and configure Fedora Linux in a virtual machine.
- Explore Linux system information and network configuration.
- Understand RPM-based package management using DNF.
- Manage system services using systemd.
- Install and configure the Nginx web server.
- Deploy and test a web server through a browser.
- Install and access Cockpit for web-based system administration.
- Compare Fedora and Ubuntu administration tools.

## 1. Fedora System Information

Verified the installed Fedora version and edition, along with basic operating system information.

**Screenshot:**

![Fedora System Information](screenshots/01-fedora-system-information.jpg)

## 2. DNF Package Management

Explored the DNF package manager, including package manager information and package searches.

**Screenshots:**

![DNF Package Manager](screenshots/02-dnf-package-manager.jpg)

![DNF Search Nginx](screenshots/03-dnf-search-nginx.jpg)

## 3. Nginx Installation and Service Management

Installed the Nginx web server and managed its service using systemd.

The lab included:

- Installing the Nginx package.
- Starting and enabling the Nginx service.
- Checking service status using systemctl.
- Verifying that the service was running.

**Screenshots:**

![Nginx Installation](screenshots/04-nginx-installation.jpg)

![Nginx Service Status](screenshots/05-nginx-service-status.jpg)

## 4. Cockpit – Web-Based System Administration

Installed Cockpit and accessed its web-based administration interface through a browser.

The Cockpit dashboard provides a graphical overview of system resources and administrative information.

**Screenshots:**

![Cockpit Installation](screenshots/06-cockpit-installation.jpg)

![Cockpit Dashboard](screenshots/07-cockpit-dashboard.jpg)

## 5. Nginx Web Server Verification

Accessed the Nginx web server through its IP address in a browser to verify that the web server was responding successfully.

**Screenshot:**

![Nginx Web Server Test](screenshots/08-nginx-web-server-test.jpg)

## 6. Fedora and Ubuntu Comparison

The lab also explored differences between Fedora and Ubuntu, particularly in package management and system administration.

| Feature | Fedora | Ubuntu |
|---|---|---|
| Distribution Base | Independent distribution | Debian-based |
| Package Format | RPM | DEB |
| Package Manager | DNF | APT |
| Service Manager | systemd | systemd |
| Security Framework | SELinux | AppArmor (default) |
| Firewall Management | firewalld | UFW (commonly used) |

Both distributions provide powerful Linux administration capabilities, but differ in their package management approaches, release models, and default security configurations.

## Technologies and Tools

- Fedora Linux 45 Workstation
- VMware Workstation
- DNF
- RPM
- systemd
- Nginx
- Cockpit
- Linux Terminal
- Networking and NAT

## Key Skills Demonstrated

- Linux installation and virtual machine configuration
- Linux package management
- Service administration with systemd
- Web server installation and verification
- Basic network configuration and troubleshooting
- Web-based Linux system administration
- Linux distribution comparison

## Project Notes

This project was completed in a virtualized lab environment for educational and practical learning purposes.

**Note:** Fedora Workstation was installed in this lab. The administration tools and concepts explored are also relevant to Fedora Server environments.

---

**Project:** Linux System Administration Lab  
**Platform:** Fedora Linux 45 Workstation
