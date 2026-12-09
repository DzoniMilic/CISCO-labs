# Firewall Security Testing

## 1. Purpose

This document records security tests performed on the Cisco ASA 5506-X firewall.

The objective is to verify that the configured ACL policies permit approved communication and block unauthorized traffic between the INSIDE, DMZ, and OUTSIDE security zones.

All results refer to the Packet Tracer lab environment.

## 2. Security Zones

| Zone | Network | Security Level | Role |
|---|---|---:|---|
| INSIDE | 192.168.100.0/24 | 100 | Trusted internal LAN |
| DMZ | 172.16.10.0/28 | 70 | Server network |
| OUTSIDE | 8.8.8.0/24 | 0 | Simulated external network |

The ASA uses inbound ACLs to control traffic entering each security interface.

## 3. Active Security Policies

| ACL | Interface | Direction | Purpose |
|---|---|---|---|
| INSIDE_IN | INSIDE | In | Controls traffic originating from INSIDE |
| DHCP_RELAY_IN | DMZ | In | Controls selected traffic originating from DMZ |
| OUTSIDE_IN | OUTSIDE | In | Controls selected inbound ICMP traffic |

`DMZ_IN` is configured but not applied to an interface. It does not enforce traffic filtering in the final configuration.

## 4. Permitted Traffic Tests

| Test ID | Source | Destination | Service | Result |
|---|---|---|---|---|
| ST-01 | INSIDE client | WEB-SRV | HTTP | Permitted |
| ST-02 | INSIDE client | WEB-SRV | HTTPS | ACL permit configured; application test not recorded |
| ST-03 | INSIDE client | DNS-SRV | DNS | Permitted |
| ST-04 | INSIDE client | EMAIL-SRV | SMTP | Successful |
| ST-05 | INSIDE client | EMAIL-SRV | POP3 | Successful |
| ST-06 | INSIDE client | DMZ network | ICMP | Successful |
| ST-07 | INSIDE client | 8.8.8.8 | ICMP | Successful |
| ST-08 | WEB-SRV | 8.8.8.8 | ICMP | Successful |

## 5. Restricted Traffic Tests

| Test ID | Source | Destination | Service | Result |
|---|---|---|---|---|
| ST-09 | INSIDE client | EMAIL-SRV | FTP | Denied |
| ST-10 | OUTSIDE PC4 | WEB-SRV | HTTP | Blocked |
| ST-11 | OUTSIDE PC4 | DNS-SRV | DNS | Blocked |
| ST-12 | OUTSIDE PC4 | DMZ host | ICMP | Blocked |
| ST-13 | OUTSIDE PC4 | INSIDE host | ICMP | Blocked |
| ST-14 | OUTSIDE PC4 | INSIDE host | HTTP | Blocked |
| ST-15 | WEB-SRV | INSIDE client | ICMP | Blocked |
| ST-16 | OUTSIDE PC4 | Internal email account | SMTP | Connection timeout |

## 6. ACL Verification

The following command was used to inspect configured ACL entries and their hit counters:

```cisco
show access-list
```

The active ACLs contain explicit permit statements for approved traffic.

Traffic that does not match a permit statement is subject to the implicit deny at the end of the ACL.

The FTP test provided a practical example of this behavior.

In Packet Tracer Simulation Mode, the packet was inspected at the ASA and dropped because it did not match an explicit permit statement in `INSIDE_IN`.

## 7. OUTSIDE Access Restrictions

The simulated external network is not allowed unrestricted access to internal services.

Tests from PC4 confirmed that the following unsolicited inbound attempts were blocked:

- HTTP access to WEB-SRV.
- DNS access to DNS-SRV.
- ICMP access to DMZ hosts.
- ICMP and HTTP access to INSIDE hosts.
- SMTP access to an internal email account.

These results demonstrate that outbound Dynamic PAT does not provide unrestricted inbound access to internal hosts.

## 8. DMZ-to-INSIDE Restrictions

The DMZ is a partially trusted network.

Although selected server responses and application traffic are permitted, unrestricted communication from DMZ toward INSIDE is not allowed.

A ping attempt from WEB-SRV to an INSIDE client was blocked.

This confirms that the DMZ is not treated as an extension of the trusted internal network.

## 9. Security Verification Commands

The following ASA commands were used:

```cisco
show access-list
show nat
show xlate
show route
show running-config
```

These commands help verify:

- Configured ACL entries.
- ACL hit counters.
- NAT policy and translation activity.
- Routing information.
- The overall running configuration.

Packet Tracer Simulation Mode and OSI Model inspection were also used to identify where denied packets were dropped.

## 10. Security Test Summary

| Security Requirement | Result |
|---|---|
| Permit approved INSIDE-to-DMZ services | Verified |
| Permit internal email communication | Verified |
| Restrict unauthorized FTP | Verified |
| Restrict unsolicited OUTSIDE-to-DMZ traffic | Verified |
| Restrict unsolicited OUTSIDE-to-INSIDE traffic | Verified |
| Restrict unsolicited DMZ-to-INSIDE ICMP | Verified |
| Permit tested outbound PAT connectivity | Verified |

## 11. Security Scope and Limitations

This lab demonstrates basic perimeter firewall controls using interface security levels, ACLs, static routing, and Dynamic PAT.

It does not implement:

- High Availability or firewall failover.
- VPN connectivity.
- Intrusion Prevention System (IPS).
- Advanced threat detection.
- Static NAT or public inbound web publishing.
- Production monitoring and centralized logging.

The results are based on Packet Tracer simulation and should not be interpreted as a complete production security assessment.

## 12. Conclusion

The security tests confirmed that the ASA enforces the intended traffic policy between the three network zones.

Approved services are accessible, while selected unauthorized connections are blocked.

The project demonstrates the importance of combining routing, NAT, ACL configuration, and systematic security testing when deploying a perimeter firewall.
