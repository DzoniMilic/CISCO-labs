# DMZ Server Addressing and Services

## 1. DMZ Network

| Parameter | Value |
|---|---|
| Network | 172.16.10.0/28 |
| Subnet Mask | 255.255.255.240 |
| Default Gateway | 172.16.10.1 |
| ASA Interface | GigabitEthernet1/2 |
| ASA Security Level | 70 |

## 2. Server Addressing

| Server | IP Address | Subnet Mask | Default Gateway | Primary Role |
|---|---|---|---|---|
| DNS-SRV | 172.16.10.7 | 255.255.255.240 | 172.16.10.1 | DNS |
| WEB-SRV | 172.16.10.9 | 255.255.255.240 | 172.16.10.1 | HTTP |
| DHCP-SRV | 172.16.10.10 | 255.255.255.240 | 172.16.10.1 | DHCP |
| EMAIL-SRV | 172.16.10.11 | 255.255.255.240 | 172.16.10.1 | SMTP / POP3 |

## 3. DNS Configuration

DNS server: `172.16.10.7`

Configured DNS record:

| Record Type | Hostname | Address |
|---|---|---|
| A | www.lab.local | 172.16.10.9 |

The DNS service resolves the internal web server hostname to its DMZ IP address.

## 4. Web Server Configuration

Web server: `172.16.10.9`

- HTTP service: Enabled
- HTTPS service: Permitted by the INSIDE_IN ACL
- Internal URL: `http://www.lab.local`
- Direct access: `http://172.16.10.9`

## 5. DHCP Server Configuration

DHCP server: `172.16.10.10`

DHCP pool: `INSIDE-LAN`

| Parameter | Value |
|---|---|
| Default Gateway | 192.168.100.1 |
| DNS Server | 172.16.10.7 |
| Starting IP Address | 192.168.100.100 |
| Subnet Mask | 255.255.255.0 |
| Maximum Users | 50 |
| Address Range | 192.168.100.100–192.168.100.149 |

DHCP requests from the INSIDE LAN are relayed by router R1 using:

```cisco
interface GigabitEthernet0/1
 ip helper-address 172.16.10.10
```

## 6. Email Server Configuration

Email server: `172.16.10.11`

| Parameter | Value |
|---|---|
| Domain | lab.com |
| SMTP | Enabled |
| POP3 | Enabled |

Configured accounts:

| Username | Email Address |
|---|---|
| pc0 | pc0@lab.com |
| pc1 | pc1@lab.com |

Both accounts use the lab password configured on the Packet Tracer server.

## 7. DMZ Security Notes

- Servers use the ASA DMZ interface as their default gateway.
- Access from INSIDE to DMZ services is controlled by the `INSIDE_IN` ACL.
- Responses from DMZ servers toward INSIDE are controlled by `DHCP_RELAY_IN`.
- The DMZ network uses Dynamic PAT for outbound connectivity through the ASA.
- Direct inbound access from the simulated OUTSIDE network to internal DMZ services is restricted by the `OUTSIDE_IN` ACL and the ASA security policy.

## 8. Verification

The following functions were tested:

- DHCP address assignment to INSIDE clients.
- DNS resolution of `www.lab.local`.
- HTTP access from INSIDE clients to WEB-SRV.
- SMTP delivery from PC0 to PC1.
- POP3 retrieval by PC1.
- Restricted access from OUTSIDE clients to DMZ services.
