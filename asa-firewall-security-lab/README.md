# Cisco ASA 5506-X Firewall – Network Security Lab

## Project Overview

This project demonstrates the configuration and verification of a network security architecture using a Cisco ASA 5506-X firewall in Cisco Packet Tracer.

The lab is designed around three security zones:

- **INSIDE** – trusted internal network.
- **DMZ** – partially trusted network hosting public-facing and infrastructure servers.
- **OUTSIDE** – untrusted external network simulating the Internet.

The main objective is to control traffic between these security zones using firewall interfaces, security levels, access control lists (ACLs), static routing, Dynamic PAT, and inspection policies.

The project also demonstrates DHCP relay, DNS resolution, HTTP access, email communication, and security verification through positive and negative connectivity tests.

## Lab Environment

| Component | Details |
|---|---|
| Firewall | Cisco ASA 5506-X |
| ASA Software | Version 9.6(1) |
| Simulation Platform | Cisco Packet Tracer |
| Internal Router | Cisco 2911 (R1) |
| External Router | Cisco 2911 (ISP) |
| Switches | Cisco Catalyst 2960 |
| Routing | Static routing |
| NAT | Dynamic PAT |
| Security | Interface security levels and ACLs |

## Network Architecture

The network is divided into three security zones connected through the ASA firewall.

### Security Zones

| Zone | Network | Security Level | Purpose |
|---|---|---:|---|
| INSIDE | 192.168.100.0/24 | 100 | Trusted internal clients |
| DMZ | 172.16.10.0/28 | 70 | Servers and infrastructure services |
| OUTSIDE | 8.8.8.0/24 | 0 | Simulated external network |

### ASA Firewall Interfaces

| Interface | Nameif | IP Address | Security Level |
|---|---|---|---:|
| GigabitEthernet1/1 | INSIDE | 10.10.10.1/30 | 100 |
| GigabitEthernet1/2 | DMZ | 172.16.10.1/28 | 70 |
| GigabitEthernet1/3 | OUTSIDE | 20.20.20.1/30 | 0 |

### Network Topology

The topology diagram is stored in:

`topology/network-topology.png`

## IP Addressing Plan

### INSIDE Network

| Device | Interface | IP Address | Default Gateway |
|---|---|---|---|
| R1 | GigabitEthernet0/0 | 10.10.10.2/30 | 10.10.10.1 |
| R1 | GigabitEthernet0/1 | 192.168.100.1/24 | – |
| PC0–PC3 | NIC | DHCP (192.168.100.100–149) | 192.168.100.1 |

### DMZ Network

| Device | IP Address | Default Gateway | Role |
|---|---|---|---|
| ASA DMZ | 172.16.10.1/28 | – | Default gateway |
| DNS-SRV | 172.16.10.7/28 | 172.16.10.1 | DNS |
| WEB-SRV | 172.16.10.9/28 | 172.16.10.1 | HTTP |
| DHCP-SRV | 172.16.10.10/28 | 172.16.10.1 | DHCP |
| EMAIL-SRV | 172.16.10.11/28 | 172.16.10.1 | SMTP / POP3 |

### OUTSIDE Network

| Device | Interface | IP Address | Default Gateway |
|---|---|---|---|
| ISP | GigabitEthernet0/0 | 20.20.20.2/30 | 20.20.20.1 |
| ISP | GigabitEthernet0/1 | 8.8.8.1/24 | – |
| Server4 | NIC | 8.8.8.8/24 | 8.8.8.1 |
| PC4 | NIC | 8.8.8.10/24 | 8.8.8.1 |
| PC5 | NIC | 8.8.8.11/24 | 8.8.8.1 |

**Note:** The 8.8.8.0/24 network is used as a simulated external network inside Packet Tracer. It does not represent a real Internet connection.

## Implemented Features

### 1. Firewall Interface Configuration

Three ASA interfaces are configured with separate security levels:

- INSIDE – security level 100.
- DMZ – security level 70.
- OUTSIDE – security level 0.

This establishes the security-zone boundaries and provides the basis for traffic control.

### 2. Static Routing

Static routes are configured on the ASA to reach the internal LAN and the simulated external network.

The firewall has:
- A route to `192.168.100.0/24` through R1.
- A route to `8.8.8.0/24` through the ISP router.
- A default route through the ISP router.

R1 and ISP also have their respective default routes configured toward the ASA.

### 3. DHCP Relay

The DHCP server is located in the DMZ, while DHCP clients are located in the INSIDE network.

R1 forwards DHCP requests using:

`ip helper-address 172.16.10.10`

The DHCP pool assigns addresses in the `192.168.100.100–192.168.100.149` range.

The DHCP configuration provides:
- Client IP addresses.
- Default gateway.
- DNS server address.

### 4. DNS and HTTP Services

The DNS server is hosted in the DMZ at `172.16.10.7`.

The lab includes name resolution for:

`www.lab.local`

The hostname resolves to the WEB server at `172.16.10.9`.

Internal clients can access the web server using HTTP.

### 5. Dynamic PAT

Dynamic Port Address Translation is configured for both INSIDE and DMZ networks.

The ASA translates private source addresses to the OUTSIDE interface address when traffic is sent toward the simulated external network.

Configured NAT objects:

- `INSIDE-OUT` – 192.168.100.0/24.
- `DMZ-OUT` – 172.16.10.0/28.

Both use Dynamic PAT with the OUTSIDE interface address.

No Static NAT or inbound public web-server publishing is configured in this lab.

### 6. Access Control Lists

Three ACLs are actively applied to the firewall interfaces.

| ACL | Applied Interface | Direction | Purpose |
|---|---|---|---|
| INSIDE_IN | INSIDE | Inbound | Controls internal client traffic |
| DHCP_RELAY_IN | DMZ | Inbound | Controls DMZ-to-INSIDE and DMZ-to-OUTSIDE traffic |
| OUTSIDE_IN | OUTSIDE | Inbound | Allows specific ICMP return traffic used in Packet Tracer tests |

The ACL policy permits selected services while restricting unauthorized communication.

INSIDE clients are permitted to access selected DMZ services, including HTTP, DNS, SMTP and POP3.

The DMZ is not allowed unrestricted access to the INSIDE network.

Unsolicited access from OUTSIDE to INSIDE and DMZ is restricted.

### 7. Inspection Policy

The global inspection policy includes:

- DNS inspection.
- FTP inspection.
- ICMP inspection.
- TFTP inspection.

These inspection rules support the handling of selected traffic through the firewall.

### 8. Email Services

The EMAIL-SRV hosts SMTP and POP3 services.

The lab includes two internal email accounts:

- `pc0@lab.com`
- `pc1@lab.com`

Internal email communication is permitted through the appropriate ACL rules.

An external client is also used to verify that unauthorized email access is blocked.

## Security Policy

The intended traffic policy is based on least privilege.

| Source | Destination | Service | Expected Result |
|---|---|---|---|
| INSIDE | WEB-SRV | HTTP | Permit |
| INSIDE | DNS-SRV | DNS | Permit |
| INSIDE | EMAIL-SRV | SMTP / POP3 | Permit |
| INSIDE | DMZ | ICMP | Permit |
| INSIDE | OUTSIDE | ICMP to 8.8.8.8 | Permit |
| DMZ | INSIDE | Selected service responses | Permit |
| DMZ | INSIDE | Unrestricted access | Deny |
| DMZ | OUTSIDE | ICMP to 8.8.8.8 | Permit |
| OUTSIDE | INSIDE | Unsolicited access | Deny |
| OUTSIDE | DMZ | HTTP, DNS and ICMP | Deny |

The OUTSIDE_IN ICMP rules are explicit exceptions used for the Packet Tracer simulation. They should not be interpreted as a general recommendation to permit unsolicited ICMP traffic in a production firewall deployment.

## Verification and Testing

The following functionality has been tested in Packet Tracer.

| Test | Result |
|---|---|
| DHCP address assignment to INSIDE clients | Passed |
| DNS resolution of www.lab.local | Passed |
| INSIDE HTTP access to WEB-SRV | Passed |
| INSIDE ICMP access to DMZ servers | Passed |
| Unauthorized FTP access from INSIDE | Blocked |
| Internal SMTP email delivery | Passed |
| Internal POP3 email retrieval | Passed |
| External email access to internal account | Blocked |
| INSIDE to simulated external network using PAT | Passed |
| DMZ to simulated external network using PAT | Passed |
| OUTSIDE to INSIDE access | Blocked |
| OUTSIDE to DMZ HTTP, DNS and ICMP access | Blocked |

NAT operation was verified using `show nat` and `show xlate`.

ACL operation was verified using `show access-list` and its hit counters.

Detailed test results and supporting screenshots are maintained in the `verification/` and `screenshots/` directories.

## Repository Structure

```text
asa-firewall-security-lab/
│
├── README.md
│
├── topology/
│   ├── network-topology.png
│   └── ip-addressing-table.md
│
├── configurations/
│   ├── ASA/
│   │   └── perimeter-fw.txt
│   ├── routers/
│   │   ├── R1.txt
│   │   └── ISP.txt
│   └── servers/
│       └── server-addressing.md
│
├── documentation/
│   ├── ASA-configuration-guide.md
│   ├── routing-and-connectivity.md
│   ├── DHCP-relay.md
│   ├── NAT-PAT.md
│   └── troubleshooting.md
│
├── verification/
│   ├── connectivity-tests.md
│   ├── NAT-verification.md
│   └── security-tests.md
│
└── screenshots/
    ├── topology/
    ├── configuration/
    └── troubleshooting/
```

## Project Scope and Limitations

This is a simulated learning environment built in Cisco Packet Tracer.

The project focuses on:
- Firewall configuration and traffic filtering.
- Network segmentation.
- Static routing.
- DHCP relay.
- DNS and application services.
- Dynamic PAT.
- ACL-based security policies.
- Connectivity and security verification.

Packet Tracer does not reproduce every behavior of a physical Cisco ASA appliance. Results should therefore be interpreted in the context of the simulation environment.

## Author

**Cisco ASA Firewall Security Lab**

Hands-on networking project covering firewall configuration, network segmentation, NAT, ACLs, infrastructure services and security verification.

Repository: [CISCO-labs](https://github.com/DzoniMilic/CISCO-labs)
