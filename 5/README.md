# Integrated Network Infrastructure & Sophos Firewall Lab

## Project Overview

This project demonstrates the design and configuration of a small corporate network in a virtual lab environment.

The lab integrates Windows Server infrastructure services with Sophos Firewall to provide centralized network management, domain services, IP address assignment, DNS resolution, and controlled internet connectivity.

The project focuses on understanding how different infrastructure and networking components work together in a real-world business environment.

## Lab Objectives

- Configure Windows Server as a Domain Controller.
- Install and configure Active Directory Domain Services (AD DS).
- Configure DNS and DHCP services.
- Create and join a Windows client to a domain.
- Configure Sophos Firewall LAN and WAN interfaces.
- Create firewall rules to manage LAN-to-WAN traffic.
- Configure NAT using Masquerading.
- Verify network connectivity and review firewall logs.

## Lab Topology

```text
                  Cloud0
                (External)
                    |
                    |
             Sophos Firewall
                    |
             PortB - WAN (DHCP)
             PortA - LAN
             192.168.10.1/24
                    |
               Cisco Switch
                    |
          +---------+----------+
          |                    |
         DC01             Windows Client
    192.168.10.10              DHCP
          |
    +-----+-----+
    |     |     |
   AD DS  DNS  DHCP
```

## IP Addressing Plan

| Device | IP Address | Role |
|---|---|---|
| Sophos LAN (PortA) | 192.168.10.1/24 | Default Gateway |
| DC01 | 192.168.10.10/24 | Domain Controller, DNS, DHCP |
| Windows Client | DHCP | Domain Client |
| Sophos WAN (PortB) | DHCP | External Connectivity |

### DHCP Configuration

- DHCP Server: DC01
- DHCP Scope: `192.168.10.100 – 192.168.10.200`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.10.1`
- DNS Server: `192.168.10.10`
- Domain Name: `company.local`

## Technologies & Tools

- Windows Server
- Active Directory Domain Services (AD DS)
- DNS
- DHCP
- Sophos Firewall (SFOS 21.0.0)
- Cisco Switch
- PNETLab
- Windows Client

## Implementation

### 1. Windows Server Configuration

- Configured Windows Server with a static IP address.
- Installed Active Directory Domain Services.
- Promoted the server to a Domain Controller.
- Created the domain `company.local`.
- Configured DNS for domain name resolution.
- Installed and configured DHCP.
- Created a DHCP scope for client devices.

### 2. Windows Client Configuration

- Configured the client to obtain its IP address automatically.
- Verified DHCP address assignment.
- Joined the client to the `company.local` domain.
- Tested connectivity with the Domain Controller.
- Verified DNS resolution.

### 3. Sophos Firewall Configuration

- Configured PortA as the LAN interface with IP address `192.168.10.1/24`.
- Configured PortB as the WAN interface using DHCP.
- Created a LAN-to-WAN firewall rule to allow selected services.
- Configured a separate NAT rule using Masquerading.
- Tested external network connectivity.

### 4. Firewall Rules & Validation

- Created a LAN-to-WAN firewall rule to allow outbound traffic.
- Configured a temporary test rule targeting the Windows client.
- Reviewed firewall logs during the traffic filtering test.
- Disabled the temporary test rule after testing.
- Verified the return of normal internet connectivity.

## Testing & Verification

The following configurations and tests were performed:

| Test | Purpose |
|---|---|
| DHCP Lease | Verify automatic IP address assignment |
| Domain Join | Verify client integration with Active Directory |
| Ping DC01 | Test connectivity to the Domain Controller |
| DNS Lookup | Verify domain name resolution |
| Ping Gateway | Verify connectivity to Sophos LAN |
| External Connectivity | Test internet connectivity |
| Firewall Rules | Configure and review traffic filtering rules |
| NAT Configuration | Configure outbound address translation |
| Firewall Logs | Review firewall traffic logs |
| Internet Restoration | Verify connectivity after disabling the temporary test rule |

## Screenshots

Screenshots documenting the configuration and testing process are available in the `Screenshots` folder.

| Screenshot | Description |
|---|---|
| 01–05 | Windows Server, DHCP, DNS, Domain Join and Client Tests |
| 06 | Sophos WAN Interface |
| 07 | LAN-to-WAN Firewall Rule |
| 08 | LAN-to-WAN NAT Rule |
| 09 | Client Network Configuration |
| 10 | Internet Connectivity Test |
| 11 | Firewall Block Log |
| 12 | Firewall Block Rule |


## Key Learning Outcomes

Through this project, I gained practical experience with:

- Configuring Windows Server infrastructure services.
- Managing users and domain-based client environments.
- Understanding the relationship between DHCP, DNS, and Active Directory.
- Configuring LAN and WAN interfaces on Sophos Firewall.
- Understanding firewall rules and NAT Masquerading.
- Reviewing firewall logs and investigating network traffic.
- Troubleshooting connectivity between network devices.
- Integrating server infrastructure with network security components.

## Notes

This project was completed in a virtual lab environment for learning and practical training purposes. No production network was modified.

---

**Author:** Malak Al-Subani

**Field:** Computer Engineering | IT Infrastructure | Networking
