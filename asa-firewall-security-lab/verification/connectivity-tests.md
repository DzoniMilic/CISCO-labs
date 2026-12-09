# Connectivity Verification and Test Results

## 1. Purpose

This document records connectivity tests performed in the Cisco ASA 5506-X firewall lab.

The objective is to verify communication between the INSIDE, DMZ, and OUTSIDE zones and confirm that firewall restrictions are enforced.

Tests are divided into:

- Permitted connectivity tests.
- Restricted connectivity tests.
- Application-level tests.

All results refer to the Packet Tracer lab environment.

## 2. Test Environment

| Component | IP Address |
|---|---|
| INSIDE client (PC0) | DHCP: 192.168.100.104 (observed during testing) |
| R1 LAN interface | 192.168.100.1 |
| ASA INSIDE | 10.10.10.1 |
| ASA DMZ | 172.16.10.1 |
| DNS-SRV | 172.16.10.7 |
| WEB-SRV | 172.16.10.9 |
| DHCP-SRV | 172.16.10.10 |
| EMAIL-SRV | 172.16.10.11 |
| ASA OUTSIDE | 20.20.20.1 |
| ISP external gateway | 8.8.8.1 |
| External test host | 8.8.8.8 |

## 3. Permitted Connectivity Tests

| Test ID | Source | Destination | Protocol / Service | Expected Result | Observed Result |
|---|---|---|---|---|---|
| CT-01 | PC0 | R1 (192.168.100.1) | ICMP | Permit | Not separately recorded |
| CT-02 | PC0 | DNS-SRV (172.16.10.7) | DNS | Permit | Successful DNS resolution |
| CT-03 | PC0 | WEB-SRV (172.16.10.9) | HTTP | Permit | Successful |
| CT-04 | PC0 | WEB-SRV (172.16.10.9) | ICMP | Permit | Successful |
| CT-05 | PC0 | 8.8.8.8 | ICMP | Permit | Successful |
| CT-06 | WEB-SRV | 8.8.8.8 | ICMP | Permit | Successful |
| CT-07 | PC0 | EMAIL-SRV | SMTP | Permit | Successful email send |
| CT-08 | PC1 | EMAIL-SRV | POP3 | Permit | Successful email retrieval |

## 4. Restricted Connectivity Tests

| Test ID | Source | Destination | Protocol / Service | Expected Result | Observed Result |
|---|---|---|---|---|---|
| CT-09 | PC0 | EMAIL-SRV | FTP | Deny | Denied by INSIDE_IN implicit deny |
| CT-10 | PC4 | WEB-SRV | HTTP | Deny | Blocked |
| CT-11 | PC4 | DNS-SRV | DNS | Deny | Blocked |
| CT-12 | PC4 | DMZ host | ICMP | Deny | Blocked |
| CT-13 | PC4 | INSIDE host | ICMP | Deny | Blocked |
| CT-14 | PC4 | INSIDE host | HTTP | Deny | Blocked |
| CT-15 | WEB-SRV | INSIDE client | ICMP | Deny | Blocked |
| CT-16 | PC4 | Internal email account | SMTP | Deny | Connection timeout |

## 5. Application-Level Verification

### 5.1 DHCP

- DHCP service enabled on DHCP-SRV.
- INSIDE clients successfully obtained dynamic IP addresses.
- Assigned addresses belonged to the configured DHCP pool.
- Default gateway and DNS server information were received.

### 5.2 DNS

DNS record:

```text
www.lab.local → 172.16.10.9
```

The client successfully resolved the hostname.

### 5.3 HTTP

The following URLs were tested from PC0:

```text
http://172.16.10.9
http://www.lab.local
```

Both tests were successful.

### 5.4 Email

The following internal email workflow was tested:

1. PC0 sent an email to `pc1@lab.com`.
2. PC1 retrieved the message using POP3.
3. The message was successfully received.

External access to the internal email account was tested separately and timed out.

## 6. Firewall Policy Verification

The following commands were used to verify firewall policy and traffic processing:

```cisco
show access-list
show nat
show xlate
```

The ACL hit counters confirmed that selected rules were matching traffic during testing.

NAT counters and translation entries confirmed that both INSIDE and DMZ traffic used Dynamic PAT when accessing the simulated external network.

## 7. Test Result Summary

| Test Category | Result |
|---|---|
| DHCP Relay | Successful |
| DNS Resolution | Successful |
| INSIDE to DMZ HTTP | Successful |
| INSIDE to DMZ ICMP | Successful |
| INSIDE to OUTSIDE ICMP | Successful |
| DMZ to OUTSIDE ICMP | Successful |
| Internal SMTP / POP3 | Successful |
| Unauthorized FTP | Blocked |
| OUTSIDE to DMZ | Blocked |
| OUTSIDE to INSIDE | Blocked |
| DMZ to INSIDE unsolicited ICMP | Blocked |

## 8. Conclusion

The connectivity tests confirmed that the lab provides the intended communication between network zones while enforcing selected security restrictions.

INSIDE clients can access approved DMZ services and permitted external destinations.

DMZ servers can initiate tested outbound communication, while unsolicited access from OUTSIDE to internal services is restricted.

The results demonstrate the combined operation of routing, ACL filtering, DHCP Relay, DNS, application services, and Dynamic PAT.

**Note:** Test results represent the observed Packet Tracer environment. A test marked as successful or blocked should not be interpreted as a general statement about all Cisco ASA software versions or production deployments.
