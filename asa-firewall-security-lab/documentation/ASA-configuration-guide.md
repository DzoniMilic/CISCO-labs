# Cisco ASA 5506-X – Configuration Guide

## 1. Overview

This document describes the configuration and security logic of the Cisco ASA 5506-X firewall used in the Packet Tracer lab.

The ASA acts as the perimeter firewall between three network security zones:

- INSIDE – trusted internal network.
- DMZ – partially trusted network hosting application and infrastructure servers.
- OUTSIDE – simulated Internet network.

The firewall controls inter-zone traffic through interface security levels, routing, access control lists (ACLs), Network Address Translation (NAT), and inspection policies.

## 2. Interface Configuration

The ASA uses three routed interfaces.

| Interface | Nameif | IP Address | Subnet Mask | Security Level |
|---|---|---|---|---|
| GigabitEthernet1/1 | INSIDE | 10.10.10.1 | 255.255.255.252 | 100 |
| GigabitEthernet1/2 | DMZ | 172.16.10.1 | 255.255.255.240 | 70 |
| GigabitEthernet1/3 | OUTSIDE | 20.20.20.1 | 255.255.255.252 | 0 |

### Security Level Logic

The ASA assigns a security level to each interface.

- INSIDE (100) is the highest-trust zone.
- DMZ (70) has an intermediate trust level.
- OUTSIDE (0) is the lowest-trust zone.

By default, the ASA permits traffic from a higher-security interface toward a lower-security interface, while traffic in the opposite direction is restricted unless explicitly permitted.

In this lab, ACLs are used to define the permitted traffic more precisely.

## 3. Routing Configuration

The ASA uses static routes to reach the internal LAN and the simulated external network.

```cisco
route INSIDE 192.168.100.0 255.255.255.0 10.10.10.2 1
route OUTSIDE 8.8.8.0 255.255.255.0 20.20.20.2 1
route OUTSIDE 0.0.0.0 0.0.0.0 20.20.20.2 1
```

Routing design:

- The internal LAN is reached through router R1.
- The simulated Internet network is reached through the ISP router.
- The default route forwards unknown destinations toward the ISP router.

## 4. Network Address Translation (NAT)

Dynamic PAT is configured for both INSIDE and DMZ networks.

### INSIDE PAT

```cisco
object network INSIDE-OUT
 subnet 192.168.100.0 255.255.255.0
 nat (INSIDE,OUTSIDE) dynamic interface
```

### DMZ PAT

```cisco
object network DMZ-OUT
 subnet 172.16.10.0 255.255.255.240
 nat (DMZ,OUTSIDE) dynamic interface
```

Both networks use the ASA OUTSIDE interface address (`20.20.20.1`) as their translated source address.

The purpose of Dynamic PAT is to allow multiple internal hosts to share one translated address when communicating with the simulated external network.

No Static NAT or inbound public web-server publishing is implemented in this lab.

## 5. Access Control Lists

ACLs define which traffic is permitted through the firewall.

### 5.1 INSIDE_IN

Applied inbound on the INSIDE interface.

The ACL permits selected traffic from the internal LAN to:

- WEB-SRV – HTTP and HTTPS.
- DNS-SRV – TCP and UDP DNS.
- DHCP-SRV – DHCP relay traffic.
- DMZ network – ICMP testing.
- Simulated external host 8.8.8.8 – ICMP testing.
- EMAIL-SRV – SMTP and POP3.

Other traffic is denied by the implicit deny at the end of the ACL.

### 5.2 DHCP_RELAY_IN

Applied inbound on the DMZ interface.

This ACL permits selected traffic from DMZ servers toward the INSIDE network, including:

- DHCP server replies to R1.
- HTTP responses from WEB-SRV.
- DNS responses from DNS-SRV.
- SMTP and POP3 traffic from EMAIL-SRV.
- Selected ICMP traffic used for connectivity testing.

### 5.3 OUTSIDE_IN

Applied inbound on the OUTSIDE interface.

The ACL permits ICMP echo replies from the simulated external host `8.8.8.8` toward the INSIDE and DMZ networks.

Unsolicited inbound traffic from the simulated OUTSIDE network remains restricted.

### 5.4 DMZ_IN

An additional ACL named `DMZ_IN` was created with selected DHCP and ICMP permits.

It is not applied to the DMZ interface in the final configuration and therefore does not enforce traffic filtering.

## 6. ACL Application

The active ACL bindings are:

```cisco
access-group INSIDE_IN in interface INSIDE
access-group DHCP_RELAY_IN in interface DMZ
access-group OUTSIDE_IN in interface OUTSIDE
```

`DMZ_IN` is defined but not applied.

The direction `in` means that the ACL evaluates packets as they enter the ASA through the specified interface.

## 7. Inspection Policy

The global inspection policy includes the following protocols:

- DNS
- FTP
- ICMP
- TFTP

The policy is applied globally through the configured service policy.

Protocol inspection allows the firewall to examine selected protocol traffic and, where supported, maintain information about related connections.

## 8. Verification Commands

The following commands were used to inspect the ASA configuration and operation:

```cisco
show interface ip brief
show route
show nat
show xlate
show access-list
show running-config
```

These commands provide information about:

- Interface status and IP addressing.
- Routing table entries.
- NAT rules and translation counters.
- Active translations.
- ACL entries and hit counters.
- The running configuration.

## 9. Packet Tracer Notes

This project uses Cisco ASA 5506-X functionality simulated in Packet Tracer.

Some ASA commands available on physical appliances or other software versions are not supported by the Packet Tracer implementation.

ICMP return traffic required explicit ACL entries in the tested simulation, despite ICMP inspection being configured. This behavior is documented as a Packet Tracer lab observation and should not be treated as a universal production ASA design rule.

## 10. Summary

The ASA provides centralized security enforcement between the trusted internal LAN, the DMZ server network, and the simulated external network.

The lab demonstrates:

- Interface-based security zoning.
- Static routing.
- Dynamic PAT.
- Inbound ACL filtering.
- Protocol inspection.
- Verification of NAT translations and ACL hit counters.
- Positive and negative connectivity testing.
