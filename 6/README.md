# Secure IT Infrastructure Using FortiGate

## Project Overview
This project demonstrates the configuration of a basic secure network infrastructure using a FortiGate Firewall in a virtual lab environment built with PNETLab.

The lab focuses on network segmentation, firewall policies, NAT, DNS forwarding, DHCP, and Guest Network isolation.

## Objectives
- Configure LAN and WAN interfaces.
- Configure WAN connectivity using DHCP.
- Configure default routing.
- Create firewall policies to allow LAN and Guest networks to access the Internet.
- Enable NAT for outbound traffic.
- Configure DNS forwarding.
- Create a separate Guest Network.
- Configure DHCP for Guest devices.
- Test Internet connectivity and Guest Network access restrictions.

## Network Topology

The lab contains three main network interfaces:

| Interface | Network | IP Address / Mode | Purpose |
|---|---|---|---|
| port1 | LAN | 192.168.10.1/24 | Internal Network |
| port2 | WAN | DHCP | Internet Connectivity |
| port3 | Guest | 192.168.30.1/24 | Guest Network |

![Network Topology](Screenshots/01-Network-Topology.png)

## Implementation

### 1. Interface Configuration
- Configured port1 as the internal LAN interface.
- Configured port2 as a DHCP client for WAN connectivity.
- Configured port3 with a static IP address for the Guest Network.

### 2. Firewall Policies and NAT
Created firewall policies to allow:
- LAN-to-WAN traffic.
- Guest-to-WAN traffic.

Enabled NAT to allow internal devices to access external networks.

### 3. DNS Configuration
Configured DNS forwarding on the LAN interface and configured upstream DNS servers.

### 4. Guest Network
- Created a separate Guest network using port3.
- Configured a DHCP server for Guest devices.
- Allowed Guest devices to access the Internet through a dedicated firewall policy.
- Did not create an allow policy from Guest to LAN.

## Testing and Verification

The following tests were performed:

| Test | Result |
|---|---|
| LAN Internet connectivity | Successful |
| DNS resolution using `nslookup google.com` | Successful |
| Guest DHCP address assignment | Verified |
| Guest Internet connectivity | Successful |
| Guest-to-LAN ping test | Request timed out |

**Note:** The Guest-to-LAN ping test timed out. This is an observed ICMP test result; it does not alone prove that every type of access to the LAN is blocked.

## Troubleshooting

### DNS Resolution Issue
Initially, IP connectivity worked, but DNS queries timed out.

**Troubleshooting performed:**
- Verified Internet connectivity using `ping 8.8.8.8`.
- Checked DNS resolution using `nslookup google.com`.
- Enabled DNS forwarding on the LAN interface.
- Repeated the DNS test.

**Result:** DNS resolution worked successfully.

## Screenshots

Configuration and testing screenshots will be added here:

- Network topology
- FortiGate interfaces
- WAN configuration
- Static route
- Firewall policies
- DNS configuration
- Guest interface and DHCP
- Internet connectivity tests
- Guest network isolation test

## Tools and Technologies
- FortiGate Firewall
- PNETLab
- Windows Client
- DHCP
- DNS
- NAT
- Firewall Policies
- Network Segmentation

## Learning Outcomes
- Understanding basic firewall configuration.
- Configuring network interfaces and routing.
- Implementing firewall policies and NAT.
- Troubleshooting DNS connectivity.
- Creating and testing a separate Guest Network.
- Verifying network connectivity and access restrictions.

---

**Project Type:** Hands-on Networking and Network Security Lab  
**Environment:** Virtual Lab (PNETLab)
