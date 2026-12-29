# Fedora Server vs Ubuntu Server

## Overview

Fedora and Ubuntu are popular Linux distributions that belong to different package-management families and follow different release and support approaches.

Ubuntu is based on Debian and uses APT with DEB packages, while Fedora uses RPM packages managed through DNF.

The following comparison highlights their main differences, administration tools, security approaches, and typical server use cases.

![Ubuntu and Fedora – Linux Distributions](screenshots/fedora-vs-ubuntu.png)

*Figure 1. Ubuntu and Fedora, the two Linux distributions compared in this project.*

## Distribution Comparison

| Feature | Fedora Server | Ubuntu Server |
|---|---|---|
| Distribution Family | Independent, RPM-based distribution | Debian-based distribution |
| Package Format | RPM | DEB |
| Main Package Manager | DNF | APT |
| Package Installation | `sudo dnf install package-name` | `sudo apt install package-name` |
| Release Approach | Regular releases with a relatively short support lifecycle | Regular releases, including LTS releases with longer support |
| Technology Focus | Often adopts newer upstream technologies relatively early | LTS releases emphasize longer-term stability and maintenance |
| Service Management | systemd | systemd |
| Security | SELinux commonly enabled by default; firewalld commonly used | AppArmor commonly used; firewall tools available |
| Typical Use | Development, testing, modern server workloads, and learning Red Hat ecosystem technologies | Cloud, enterprise, web hosting, development, and general server workloads |

## Package Management

One of the main differences between Fedora and Ubuntu is how software packages are installed and maintained.

### Fedora – DNF

Fedora uses DNF to manage RPM packages and their dependencies.

Common commands:

```bash
sudo dnf check-update
sudo dnf search nginx
sudo dnf install nginx
sudo dnf remove nginx
```

### Ubuntu – APT

Ubuntu uses APT to manage DEB packages and their dependencies.

Common commands:

```bash
sudo apt update
sudo apt search nginx
sudo apt install nginx
sudo apt remove nginx
```

Although both package managers provide similar functionality, their commands and package formats are not interchangeable.

## Service Management

Both distributions use systemd for service management. Administrators can use the same basic systemctl commands to start, stop, enable, and check services.

Common commands:

```bash
sudo systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl enable nginx
```

## Advantages, Limitations and Security Considerations

### Advantages

- Provides access to relatively recent Linux software and technologies.
- Uses DNF to manage packages and resolve dependencies.
- Offers server administration tools and services, including systemd and Cockpit.
- Provides a practical learning path into RPM-based Linux systems and the Red Hat ecosystem.
- Supports virtualized environments for controlled learning and testing.

### Limitations and Considerations

- Fedora has a shorter release and support lifecycle than enterprise distributions designed for long-term maintenance.
- Administrators need to plan upgrades and monitor the support status of installed releases.
- Some third-party software may be packaged differently across Linux distributions.
- Server environments may require additional command-line configuration before services become accessible.
- Virtual machine network settings and firewall rules can affect access to hosted services.

### Basic Security Practices

- Install security updates regularly and use trusted software repositories.
- Use strong passwords and protect administrative credentials.
- Use `sudo` for administrative tasks instead of routinely working as root.
- Keep SELinux enabled unless there is a well-understood reason to change its configuration.
- Open only the firewall ports and services required by the workload.
- Use HTTPS and appropriate access controls when exposing services beyond a private lab network.

## Practical Learning Outcomes

Working with Ubuntu and Fedora provided an opportunity to explore different Linux administration approaches, including:

- Package installation and management using APT and DNF.
- Linux service administration using systemd.
- Operating system information and configuration.
- Differences between RPM-based and Debian-based distributions.
- Basic server deployment, network access, and security considerations.

## Conclusion

Both Fedora Server and Ubuntu Server are capable platforms for server administration. The appropriate choice depends on the required support lifecycle, software availability, administrator experience, organizational standards, and workload.

Fedora provides a useful environment for learning newer Linux technologies and the RPM/DNF ecosystem. Ubuntu Server is a practical choice when Debian-family tools, extensive documentation, or an Ubuntu LTS support lifecycle are preferred.

Through this comparison, the practical differences between the two distributions become clearer, particularly in package management, release models, and system administration.

---

**Project:** Linux Distribution Comparison  
**Distributions:** Fedora and Ubuntu
