# Cisco ASA 5506-X Firewall – Network Security Lab

## Project Overview

This project demonstrates the configuration and troubleshooting of a Cisco ASA 5506-X firewall in a segmented enterprise network environment using Cisco Packet Tracer.

The lab focuses on firewall configuration, network segmentation, routing, DHCP relay, Dynamic PAT, stateful inspection and access control.

## Network Architecture

The network is divided into three security zones:

- **INSIDE** – Trusted internal network
- **DMZ** – Partially trusted network hosting public-facing services
- **OUTSIDE** – Untrusted external network (simulated Internet)

### Main Components

- Cisco ASA 5506-X Firewall
- Cisco 2911 Routers
- Cisco 2960 Switches
- Internal client PCs
- DMZ servers (Web, DNS, DHCP and Email)
- External client PCs and server

## Implemented Features

- Three-zone firewall architecture
- Static routing
- DHCP server and DHCP Relay
- Dynamic PAT for INSIDE and DMZ networks
- Stateful ICMP inspection
- Access Control Lists (ACLs)
- Network connectivity testing
- Firewall troubleshooting and verification

## Addressing Overview

| Network | Subnet |
|---|---|
| INSIDE | 192.168.100.0/24 |
| DMZ | 172.16.10.0/28 |
| ASA–R1 Transit | 10.10.10.0/30 |
| ASA–ISP Transit | 20.20.20.0/30 |
| OUTSIDE | 8.8.8.0/24 |

## Project Status

**Completed:**
- Basic ASA interface configuration
- Static routing
- DHCP Relay
- Dynamic PAT for INSIDE
- Dynamic PAT for DMZ
- ICMP inspection
- Initial connectivity troubleshooting

**Planned:**
- Refined DMZ security policies
- HTTP and DNS access testing
- Email service testing
- SSH and AAA administration
- Positive and negative security tests
- Additional routing exercises

## Environment

- Cisco Packet Tracer
- Cisco ASA 5506-X (Packet Tracer implementation)

## Documentation

Detailed configurations, verification commands and troubleshooting procedures are maintained in the corresponding project folders.

*Note: This is a lab environment. Packet Tracer ASA functionality may differ from a production Cisco ASA implementation.*
