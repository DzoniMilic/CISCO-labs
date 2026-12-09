# IP Addressing Table

## 1. Network Overview

The lab network is divided into three security zones:

- **INSIDE:** Internal user LAN.
- **DMZ:** Public-facing servers.
- **OUTSIDE:** Simulated external network.

Two point-to-point transit networks connect the ASA firewall to the internal router and the ISP router.

| Network | Subnet | Purpose |
|---|---|---|
| INSIDE LAN | `192.168.100.0/24` | Internal client network |
| INSIDE Transit | `10.10.10.0/30` | ASA–R1 connection |
| DMZ | `172.16.10.0/28` | Server network |
| OUTSIDE Transit | `20.20.20.0/30` | ASA–ISP connection |
| OUTSIDE LAN | `8.8.8.0/24` | Simulated external network |

## 2. ASA Firewall – PERIMETER-FW

**Device:** Cisco ASA 5506-X  
**Software:** ASA 9.6(1)

| Interface | Security Zone | IP Address | Subnet Mask | Security Level |
|---|---|---|---|---|
| GigabitEthernet1/1 | INSIDE | `10.10.10.1` | `255.255.255.252` | 100 |
| GigabitEthernet1/2 | DMZ | `172.16.10.1` | `255.255.255.240` | 70 |
| GigabitEthernet1/3 | OUTSIDE | `20.20.20.1` | `255.255.255.252` | 0 |

## 3. Internal Router – R1

**Device:** Cisco 2911

| Interface | Connected Device / Network | IP Address | Subnet Mask |
|---|---|---|---|
| GigabitEthernet0/0 | ASA INSIDE | `10.10.10.2` | `255.255.255.252` |
| GigabitEthernet0/1 | INSIDE LAN | `192.168.100.1` | `255.255.255.0` |

Default gateway / route:

`0.0.0.0/0 via 10.10.10.1`

DHCP Relay:

`ip helper-address 172.16.10.10`

## 4. DMZ Servers

**Network:** `172.16.10.0/28`  
**Default Gateway:** `172.16.10.1`

| Server | IP Address | Subnet Mask | Default Gateway | Function |
|---|---|---|---|---|
| DNS-SRV | `172.16.10.7` | `255.255.255.240` | `172.16.10.1` | DNS |
| WEB-SRV | `172.16.10.9` | `255.255.255.240` | `172.16.10.1` | HTTP |
| DHCP-SRV | `172.16.10.10` | `255.255.255.240` | `172.16.10.1` | DHCP |
| EMAIL-SRV | `172.16.10.11` | `255.255.255.240` | `172.16.10.1` | SMTP / POP3 |

### DNS Record

| Hostname | Record Type | IP Address |
|---|---|---|
| `www.lab.local` | A | `172.16.10.9` |

### Email Configuration

| Parameter | Value |
|---|---|
| Email Domain | `lab.com` |
| SMTP Server | `172.16.10.11` |
| POP3 Server | `172.16.10.11` |

## 5. INSIDE Client Network

**Network:** `192.168.100.0/24`

| Parameter | Value |
|---|---|
| Default Gateway | `192.168.100.1` |
| Subnet Mask | `255.255.255.0` |
| DNS Server | `172.16.10.7` |
| DHCP Server | `172.16.10.10` |
| DHCP Relay | R1 GigabitEthernet0/1 |

### DHCP Pool – INSIDE-LAN

| Parameter | Value |
|---|---|
| Pool Name | `INSIDE-LAN` |
| Starting IP Address | `192.168.100.100` |
| Subnet Mask | `255.255.255.0` |
| Maximum Number of Users | 50 |
| Address Range | `192.168.100.100 – 192.168.100.149` |
| Default Gateway | `192.168.100.1` |
| DNS Server | `172.16.10.7` |

## 6. ISP Router

**Device:** Cisco 2911

| Interface | Connected Device / Network | IP Address | Subnet Mask |
|---|---|---|---|
| GigabitEthernet0/0 | ASA OUTSIDE | `20.20.20.2` | `255.255.255.252` |
| GigabitEthernet0/1 | OUTSIDE LAN | `8.8.8.1` | `255.255.255.0` |

Default route:

`0.0.0.0/0 via 20.20.20.1`

## 7. OUTSIDE Network Devices

**Network:** `8.8.8.0/24`  
**Default Gateway:** `8.8.8.1`

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| ISP Router LAN Interface | `8.8.8.1` | `255.255.255.0` | N/A |
| Server4 | `8.8.8.8` | `255.255.255.0` | `8.8.8.1` |
| PC4 | `8.8.8.10` | `255.255.255.0` | `8.8.8.1` |
| PC5 | `8.8.8.11` | `255.255.255.0` | `8.8.8.1` |

**Note:** The `8.8.8.0/24` network is used as a simulated external network in Cisco Packet Tracer. It does not represent a real Internet connection.

## 8. NAT / PAT Addressing

The ASA uses Dynamic PAT to translate internal addresses to its OUTSIDE interface address.

| Source Network | NAT Type | Translated Address |
|---|---|---|
| INSIDE – `192.168.100.0/24` | Dynamic PAT | `20.20.20.1` |
| DMZ – `172.16.10.0/28` | Dynamic PAT | `20.20.20.1` |

Both INSIDE and DMZ networks use the ASA OUTSIDE interface address for PAT.

## 9. Default Gateways Summary

| Network / Device | Default Gateway |
|---|---|
| INSIDE Clients | `192.168.100.1` |
| DMZ Servers | `172.16.10.1` |
| R1 | `10.10.10.1` |
| ISP Router | `20.20.20.1` |
| OUTSIDE Clients | `8.8.8.1` |

---

**Documentation scope:** This addressing table describes the IP addressing plan used in the Cisco ASA Firewall Security Lab. All addresses correspond to the lab topology and configurations.
