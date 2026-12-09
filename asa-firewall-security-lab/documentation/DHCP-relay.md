# DHCP Relay – Configuration and Operation

## 1. Overview

This lab uses a centralized DHCP server located in the DMZ network to dynamically assign IP addresses to clients in the INSIDE LAN.

Since the DHCP server and clients are located in different IP networks, DHCP Relay is required.

Router R1 acts as the DHCP relay agent and forwards DHCP requests from the INSIDE LAN to the DHCP server.

## 2. Network Information

| Component | Address |
|---|---|
| INSIDE LAN | 192.168.100.0/24 |
| R1 LAN interface | 192.168.100.1 |
| DHCP server | 172.16.10.10 |
| DMZ gateway | 172.16.10.1 |
| DNS server | 172.16.10.7 |

## 3. DHCP Server Configuration

The DHCP service is configured on the server at `172.16.10.10`.

Pool name: `INSIDE-LAN`

| Parameter | Value |
|---|---|
| Default Gateway | 192.168.100.1 |
| DNS Server | 172.16.10.7 |
| Starting IP Address | 192.168.100.100 |
| Subnet Mask | 255.255.255.0 |
| Maximum Users | 50 |
| Address Range | 192.168.100.100–192.168.100.149 |

The DHCP server uses the ASA DMZ interface (`172.16.10.1`) as its default gateway.

## 4. DHCP Relay Configuration on R1

The relay configuration is applied to the interface receiving DHCP broadcasts from INSIDE clients.

```cisco
interface GigabitEthernet0/1
 ip address 192.168.100.1 255.255.255.0
 ip helper-address 172.16.10.10
```

The `ip helper-address` command forwards DHCP requests to the specified server.

Without DHCP Relay, a DHCP broadcast from a client would not normally cross the Layer 3 boundary between the INSIDE LAN and DMZ.

## 5. DHCP Operation

The DHCP allocation process follows four main steps, commonly known as DORA:

1. **Discover** – the client broadcasts a DHCP Discover message to locate a DHCP server.
2. **Offer** – the DHCP server responds with an available IP address and configuration parameters.
3. **Request** – the client requests the offered address.
4. **Acknowledgment** – the DHCP server confirms the lease.

### Packet Flow in This Lab

1. An INSIDE client broadcasts a DHCP Discover message.
2. R1 receives the broadcast on GigabitEthernet0/1.
3. R1 forwards the request to `172.16.10.10` as a relay agent.
4. The DHCP server selects an address from the `INSIDE-LAN` pool.
5. The server sends its response back toward R1.
6. R1 forwards the response to the requesting client.
7. The client receives its IP address, subnet mask, default gateway, and DNS server information.

The relay agent sets the DHCP gateway address field (`giaddr`) to identify the client subnet. This allows the DHCP server to select the correct address pool.

## 6. Firewall Considerations

The DHCP server is located behind the ASA in the DMZ, so the DHCP relay exchange must be permitted through the firewall.

The lab uses the following ACL entries:

### INSIDE_IN

```cisco
access-list INSIDE_IN extended permit udp host 192.168.100.1 host 172.16.10.10 eq bootps
```

This permits the DHCP relay request from R1 toward the DHCP server.

### DHCP_RELAY_IN

```cisco
access-list DHCP_RELAY_IN extended permit udp host 172.16.10.10 host 192.168.100.1 eq bootps
```

This permits the DHCP server response toward the relay agent.

ACLs are applied as follows:

```cisco
access-group INSIDE_IN in interface INSIDE
access-group DHCP_RELAY_IN in interface DMZ
```

## 7. Verification

### Client Verification

On an INSIDE PC:

- Select DHCP in the IP Configuration settings.
- Confirm that the client receives an address from `192.168.100.100–192.168.100.149`.
- Confirm subnet mask `255.255.255.0`.
- Confirm default gateway `192.168.100.1`.
- Confirm DNS server `172.16.10.7`.

### Router Verification

On R1:

```cisco
show running-config
show ip interface brief
```

Confirm that `ip helper-address 172.16.10.10` is configured on the LAN interface.

### ASA Verification

On the ASA:

```cisco
show access-list
```

Check the DHCP-related entries and their hit counters in `INSIDE_IN` and `DHCP_RELAY_IN`.

## 8. Troubleshooting

If a client does not receive an IP address, check the following:

1. Is the DHCP service enabled on the server?
2. Is the `INSIDE-LAN` pool configured correctly?
3. Is the DHCP server using the correct IP address and default gateway?
4. Is `ip helper-address 172.16.10.10` configured on R1's LAN interface?
5. Are the DHCP relay ACL entries present on the ASA?
6. Are the relevant interfaces up?
7. Is the DHCP pool exhausted?

A successful DHCP lease confirms that the client can communicate with the centralized DHCP service through the relay mechanism and the firewall policy.

## 9. Summary

DHCP Relay enables centralized IP address allocation from a server located in a different subnet.

R1 receives client broadcasts and forwards them to the DMZ DHCP server. The ASA permits the required relay traffic, while the DHCP server assigns addresses from the INSIDE LAN pool.
