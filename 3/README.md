# Task 3: DNS Configuration and Troubleshooting

## Overview
This lab focuses on configuring and troubleshooting the Domain Name System (DNS) in a Windows Server Active Directory environment.

The objective was to understand how DNS resolves domain names, configure Forward and Reverse Lookup Zones, manage DNS records, and verify Active Directory service discovery using SRV records.

## Lab Environment

- **Server:** Windows Server (Domain Controller)
- **Client:** Windows Client
- **Domain Name:** LAB.local
- **Domain Controller Hostname:** DC
- **Domain Controller IP:** 192.168.99.100
- **Client IP:** 192.168.99.109
- **DNS Server:** 192.168.99.100

## Objectives

- Understand the role of DNS in an Active Directory environment.
- Configure and inspect a Forward Lookup Zone.
- Understand and verify Host (A) records.
- Configure a Reverse Lookup Zone.
- Understand and verify PTR records.
- Test DNS name resolution using `nslookup`.
- Verify Active Directory LDAP SRV records.

## Tasks Performed

### 1. Forward Lookup Zone

Inspected the existing Forward Lookup Zone (`LAB.local`) in DNS Manager.

A Forward Lookup Zone resolves hostnames and domain names into IP addresses.

### 2. Host (A) Record

Verified the Domain Controller's Host (A) record:

- Hostname: DC
- FQDN: DC.LAB.local
- IP Address: 192.168.99.100

Used the following command to trigger DNS registration on the server:

```cmd
ipconfig /registerdns
```

### 3. Reverse Lookup Zone

Created an IPv4 Reverse Lookup Zone using the network ID:

`192.168.99`

The resulting zone was:

`99.168.192.in-addr.arpa`

A Reverse Lookup Zone allows DNS to resolve IP addresses into hostnames.

### 4. PTR Record

Verified the PTR record for the Domain Controller:

- IP Address: 192.168.99.100
- Hostname: DC.LAB.local

### 5. DNS Testing and Validation

**Forward Lookup Test**

Command:

```cmd
nslookup LAB.local
```

Expected result:

```text
Name:    LAB.local
Address: 192.168.99.100
```

**Reverse Lookup Test**

Command:

```cmd
nslookup 192.168.99.100
```

Expected result:

```text
Name:    DC.LAB.local
Address: 192.168.99.100
```

**SRV Record Test**

Command:

```cmd
nslookup -type=SRV _ldap._tcp.dc._msdcs.LAB.local
```

Result:

```text
priority = 0
weight = 100
port = 389
svr hostname = dc.lab.local
```

This confirmed that the DNS server could locate the Domain Controller's LDAP service through its SRV record.

## Troubleshooting

During testing, the reverse lookup query initially returned a Non-existent domain response.

The issue was related to the missing reverse DNS mapping for the Domain Controller's IP address.

A Reverse Lookup Zone and the required PTR record were configured, and the reverse lookup test was successful afterward.

## Results

- Forward DNS resolution tested successfully.
- Reverse DNS resolution tested successfully.
- The Domain Controller's hostname and IP mapping were verified.
- LDAP SRV record discovery was successful.
- DNS name resolution was validated from the client machine.

## Skills Practiced

- Windows Server DNS Management
- Forward and Reverse Lookup Zones
- DNS A and PTR Records
- DNS SRV Records
- Active Directory DNS Integration
- DNS Troubleshooting
- Command-Line Network Diagnostics (`nslookup`, `ipconfig`)

## Screenshots

Screenshots included in this folder:

1. Forward Lookup Zone
2. Host (A) Record
3. Reverse Lookup Zone
4. PTR Record
5. Forward Lookup Test
6. Reverse Lookup Test
7. SRV Record Test

---

**Lab Type:** Virtual Lab  
**Focus:** Windows Server Administration | DNS | Active Directory
