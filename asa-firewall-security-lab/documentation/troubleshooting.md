# Troubleshooting and Problem Resolution

## 1. Overview

This document records troubleshooting scenarios encountered during the development and testing of the Cisco ASA 5506-X firewall lab.

The purpose is to document the symptoms, diagnostic approach, identified causes, and verification steps.

The examples are based on issues observed in the Packet Tracer environment.

## 2. DHCP Client Does Not Receive an IP Address

### Symptom

An INSIDE client fails to obtain an IP address automatically.

### Troubleshooting

Check the following components:

1. DHCP service status on DHCP-SRV.
2. DHCP pool configuration.
3. Server IP addressing and default gateway.
4. R1 DHCP relay configuration.
5. ASA ACL permissions for DHCP relay traffic.

### Relevant R1 Configuration

```cisco
interface GigabitEthernet0/1
 ip helper-address 172.16.10.10
```

### Relevant ASA ACL Entries

```cisco
access-list INSIDE_IN extended permit udp host 192.168.100.1 host 172.16.10.10 eq bootps
access-list DHCP_RELAY_IN extended permit udp host 172.16.10.10 host 192.168.100.1 eq bootps
```

### Resolution and Verification

After checking the DHCP pool, relay configuration, and firewall permissions, INSIDE clients successfully obtained addresses from the configured pool:

`192.168.100.100–192.168.100.149`

The clients also received the correct default gateway and DNS server.

## 3. DNS Resolution Failure

### Symptom

The client cannot resolve `www.lab.local` to the web server IP address.

### Troubleshooting

Verify:

- DNS service is enabled.
- DNS server has the correct static IP address.
- The A record exists.
- The client has the correct DNS server address.
- DNS traffic is permitted by the ASA ACLs.

### DNS Configuration

| Parameter | Value |
|---|---|
| DNS server | 172.16.10.7 |
| Hostname | www.lab.local |
| Record type | A |
| Resolved address | 172.16.10.9 |

### Resolution and Verification

The DNS record was configured and DNS service enabled.

The client successfully resolved:

`www.lab.local → 172.16.10.9`

## 4. HTTP Access to the DMZ Web Server

### Symptom

An INSIDE client cannot access the web server.

### Troubleshooting

Check:

1. WEB-SRV IP address and default gateway.
2. HTTP service status.
3. DNS resolution, if using the hostname.
4. Routing between INSIDE and DMZ.
5. The `INSIDE_IN` ACL.
6. The return traffic policy on the DMZ interface.

### Relevant ACL Entries

```cisco
access-list INSIDE_IN extended permit tcp 192.168.100.0 255.255.255.0 host 172.16.10.9 eq www
access-list DHCP_RELAY_IN extended permit tcp host 172.16.10.9 eq www 192.168.100.0 255.255.255.0
```

### Resolution and Verification

HTTP access from an INSIDE client to WEB-SRV was successful.

Both direct IP access and hostname-based access were tested.

## 5. Unexpected FTP Traffic Denial

### Symptom

An INSIDE client attempts to access the email server using FTP, but the connection is denied.

### Troubleshooting

Packet Tracer Simulation Mode and the OSI Model inspection were used to examine packet processing at the ASA.

The inbound ACL `INSIDE_IN` was identified as the filtering point.

The traffic did not match an explicit permit statement and was dropped by the implicit deny rule.

### Resolution

No configuration change was required because FTP access to EMAIL-SRV was not part of the intended security policy.

This test confirmed that unapproved services were blocked.

## 6. Email Communication Failure

### Symptom

Email delivery or retrieval between internal clients fails.

### Troubleshooting

Verify:

1. SMTP and POP3 services are enabled.
2. The email domain is configured as `lab.com`.
3. User accounts exist on EMAIL-SRV.
4. Client email addresses are correct.
5. Incoming and outgoing mail server addresses are set to `172.16.10.11`.
6. The ASA permits SMTP and POP3 traffic in both required directions.

### Relevant ACL Entries

```cisco
access-list INSIDE_IN extended permit tcp 192.168.100.0 255.255.255.0 host 172.16.10.11 eq smtp
access-list INSIDE_IN extended permit tcp 192.168.100.0 255.255.255.0 host 172.16.10.11 eq pop3

access-list DHCP_RELAY_IN extended permit tcp host 172.16.10.11 eq smtp 192.168.100.0 255.255.255.0
access-list DHCP_RELAY_IN extended permit tcp host 172.16.10.11 eq pop3 192.168.100.0 255.255.255.0
```

### Resolution and Verification

The missing email domain configuration was identified and corrected.

The domain was set to `lab.com`, and the internal email test was successful:

- PC0 sent an email to PC1.
- PC1 successfully retrieved the message using POP3.

An external PC4 attempt to send email to an internal account timed out, consistent with the intended inbound restrictions.

## 7. ICMP Connectivity and Return Traffic

### Symptom

ICMP connectivity tests fail even though routing and NAT appear to be configured correctly.

### Troubleshooting

Check:

- Source and destination IP addresses.
- Routing tables on R1, ASA, and ISP.
- Relevant ACL entries.
- NAT translation entries.
- Return traffic permissions.

### Relevant ACL Entries

```cisco
access-list INSIDE_IN extended permit icmp 192.168.100.0 255.255.255.0 host 8.8.8.8

access-list DHCP_RELAY_IN extended permit icmp 172.16.10.0 255.255.255.240 host 8.8.8.8

access-list OUTSIDE_IN extended permit icmp host 8.8.8.8 192.168.100.0 255.255.255.0
access-list OUTSIDE_IN extended permit icmp host 8.8.8.8 172.16.10.0 255.255.255.240
```

### Resolution and Verification

Explicit ICMP permissions were added for the tested outbound and return traffic.

Successful ping tests were obtained from:

- An INSIDE client to `8.8.8.8`.
- WEB-SRV in the DMZ to `8.8.8.8`.

NAT translations were confirmed using `show xlate`.

**Packet Tracer note:** Explicit return ICMP ACL entries were required in the tested simulation despite ICMP inspection being configured. This is a lab observation, not a universal recommendation for production ASA deployments.

## 8. External Access Restrictions

### Symptom

An external host attempts to access internal or DMZ services.

### Tests

The following external access attempts were tested:

- PC4 to DMZ HTTP service.
- PC4 to DMZ DNS service.
- PC4 to DMZ host using ICMP.
- PC4 to INSIDE host using ICMP and HTTP.

### Result

The tested unsolicited inbound connections were blocked by the firewall security policy.

This confirmed that outbound PAT configuration did not create unrestricted inbound access.

## 9. Useful Diagnostic Commands

### Cisco ASA

```cisco
show interface ip brief
show route
show nat
show xlate
show access-list
show running-config
```

### Cisco Routers

```cisco
show ip interface brief
show ip route
show running-config
```

### Packet Tracer Tools

- Simulation Mode – inspect packet movement through the topology.
- OSI Model – identify the device and processing stage where a packet is dropped.
- PC Command Prompt – test IP connectivity and name resolution.
- Server Services – verify DHCP, DNS, HTTP, SMTP, and POP3 configuration.

## 10. Packet Tracer Limitations

The Packet Tracer ASA implementation does not support every command available on physical ASA appliances.

The following commands were found unsupported during this lab:

- `show conn`
- `clear xlate`
- `show running-config access-group`
- `show running-config same-security-traffic`
- `show route <IP>`
- `show route | i ...`
- `show access-list INSIDE_IN`

Use the supported diagnostic commands listed above instead.

## 11. Summary

The troubleshooting process demonstrated that connectivity problems must be analyzed across multiple layers:

- Layer 1 and Layer 2 interface connectivity.
- IP addressing and subnet configuration.
- Routing and next-hop reachability.
- Firewall ACL policy.
- NAT translation.
- Application service configuration.

A failed connectivity test does not necessarily indicate a routing failure. The cause may be an ACL restriction, missing service configuration, incorrect addressing, or missing NAT translation.

The lab emphasizes systematic troubleshooting using command output, packet simulation, and controlled positive and negative tests.
