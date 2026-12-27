# Windows Server Infrastructure Lab

### Active Directory, DNS, and DHCP Administration

## Project Overview

This hands-on lab demonstrates a small Windows Server environment
configured for centralized identity and network services. The
environment includes Windows Server machines and a Windows client, with
practical work involving Active Directory Domain Services (AD DS), DNS,
and DHCP.

This is a virtual lab created for learning and portfolio demonstration.
It is not a production deployment.

## Lab Environment

  -----------------------------------------------------------------------
  System                  Purpose                 Network details
  ----------------------- ----------------------- -----------------------
  `SRV1`                  Windows Server used to  `10.0.108.1` is shown
                          manage and demonstrate  as the default gateway
                          server roles            in the DHCP scope
                                                  options; confirm the
                                                  server's own address
                                                  before documenting it

  `SRV2`                  Windows Server Core     Static address shown in
                          with AD DS, DHCP, DNS,  the lab: `10.0.108.2`
                          and File Server roles   
                          installed               

  `LAPTOP1` / `client1`   Windows client joined   DHCP reservation/lease
                          to the domain and       shown: `10.0.108.11`
                          represented in the      
                          management consoles     
  -----------------------------------------------------------------------

**Domain:** `[Replace with your lab domain name, or keep it private]`\
**Virtualization platform:**
`[Add VMware Workstation / other platform]`\
**Operating systems:** Windows Server and Windows client (add exact
versions if you want to specify them).

> Note: The screenshots show a DHCP scope on the `10.0.108.0` network.
> Confirm the exact subnet mask and server addresses in your lab before
> adding them here.

## Technologies and Tools

-   Windows Server
-   Windows Server Core
-   Active Directory Domain Services (AD DS)
-   Active Directory Users and Computers
-   Domain-joined Windows client
-   DNS Manager
-   DHCP Manager
-   IPv4 addressing and DHCP scope options
-   Windows PowerShell

## Work Demonstrated

### 1. Active Directory

The Active Directory Users and Computers console shows an organizational
structure for an HQ environment, including containers and organizational
units for computers, servers, workstations, groups, and users. The
visible structure includes departments or teams such as Accounting and
IT, and user-related groups such as Helpdesk, SecAdmins, and SysAdmins.

### 2. DNS

The DNS Manager screenshot shows:

-   A forward lookup zone for the lab domain
-   A reverse lookup zone
-   SOA and NS records
-   Host (A) records for `client1`, `srv1`, and `srv2`

The visible host records include `10.0.108.11` for the client,
`10.0.108.1` for `srv1`, and `10.0.108.2` for `srv2`.

### 3. DHCP

The DHCP Manager screenshots show an IPv4 scope on the `10.0.108.0`
network and its configuration.

The scope options displayed include:

-   **003 Router:** `10.0.108.1`
-   **006 DNS Servers:** configured DNS server addresses
-   **015 DNS Domain Name:** the lab domain

The Address Leases view shows a DHCP client entry for `client1` at
`10.0.108.11`. It also shows a reservation for `srv2` at `10.0.108.2`
with an inactive status. `SRV2` is configured with a static IP in this
lab, so the inactive reservation is not presented as an active DHCP
lease.

## Screenshots

Place the reviewed screenshots in a folder named `screenshots/` and use
these filenames:

  -----------------------------------------------------------------------
  Filename                            Description
  ----------------------------------- -----------------------------------
  `01-server-manager.png`             Server Manager dashboard and
                                      installed role overview

  `02-active-directory.png`           Active Directory organizational
                                      structure

  `03-dns-manager.png`                DNS forward and reverse lookup
                                      zones and records

  `04-dhcp-address-leases.png`        DHCP address leases and reservation
                                      status

  `05-dhcp-scope-options.png`         DHCP router, DNS server, and domain
                                      options
  -----------------------------------------------------------------------

Add the images below after placing them in the `screenshots` folder:

### Server Manager

![Server Manager](screenshots/01-server-manager.png)

### Active Directory

![Active Directory Users and
Computers](screenshots/02-active-directory.png)

### DNS

![DNS Manager](screenshots/03-dns-manager.png)

### DHCP Address Leases

![DHCP Address Leases](screenshots/04-dhcp-address-leases.png)

### DHCP Scope Options

![DHCP Scope Options](screenshots/05-dhcp-scope-options.png)


## Key Achievements

- Installed and explored core Windows Server roles, including Active Directory Domain Services, DNS, and DHCP.
- Created an organized Active Directory structure for departments, users, computers, and security groups.
- Configured DNS forward and reverse lookup zones and reviewed SOA, NS, and A records.
- Configured DHCP scope options, including the default gateway, DNS server, and DNS domain name.
- Examined DHCP address leases and documented the use of static IP addressing for server infrastructure.
- Practiced Windows Server administration in a multi-machine virtual lab environment.



## Skills Demonstrated

-   Navigating and administering Windows Server management consoles
-   Understanding Active Directory organizational structure
-   Reviewing DNS zones and resource records
-   Configuring and reviewing DHCP scope options
-   Understanding static IP addressing versus DHCP reservations
-   Using PowerShell to inspect installed Windows Server roles and
    features
-   Documenting a virtual network lab

## Notes

-   This project documents a learning lab. Features listed as installed
    are not necessarily evidence that every role was fully configured or
    tested.
-   The `SRV2` DHCP reservation is shown as inactive because `SRV2` uses
    a static IP address in the current lab configuration.
-   Before publishing, review screenshots and blur domain names,
    usernames, MAC addresses, or other details you do not want public.
-   Replace bracketed placeholders and confirm any details marked for
    verification.

## Author

**SomayeTech**\
IT Support \| Windows Server \| Networking

[Portfolio website](#)

