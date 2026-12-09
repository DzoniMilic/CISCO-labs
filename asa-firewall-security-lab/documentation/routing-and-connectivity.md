# Routing and Connectivity

## 1. Overview

The lab topology consists of three security zones connected through a Cisco ASA 5506-X firewall.

The routing design uses:

- R1 as the internal LAN gateway.
- Cisco ASA as the perimeter firewall.
- ISP router as the gateway toward the simulated Internet network.

The ASA performs security filtering and Network Address Translation (NAT) between the zones.

## 2. Network Topology and Addressing

| Network | Subnet | Gateway / Next Hop |
|---|---|---|
| INSIDE LAN | 192.168.100.0/24 | 192.168.100.1 (R1) |
| INSIDE transit | 10.10.10.0/30 | ASA: 10.10.10.1 / R1: 10.10.10.2 |
| DMZ | 172.16.10.0/28 | 172.16.10.1 (ASA) |
| OUTSIDE transit | 20.20.20.0/30 | ASA: 20.20.20.1 / ISP: 20.20.20.2 |
| Simulated Internet | 8.8.8.0/24 | 8.8.8.1 (ISP) |

## 3. Routing Responsibilities

### 3.1 Internal Router – R1

R1 provides Layer 3 connectivity for the INSIDE LAN.

Interface configuration:

```cisco
interface GigabitEthernet0/0
 ip address 10.10.10.2 255.255.255.252

interface GigabitEthernet0/1
 ip address 192.168.100.1 255.255.255.0
 ip helper-address 172.16.10.10
```

Default route:

```cisco
ip route 0.0.0.0 0.0.0.0 10.10.10.1
```

R1 forwards traffic destined for networks outside its directly connected LAN toward the ASA.

It also relays DHCP broadcasts from the INSIDE LAN to the DHCP server located in the DMZ.

### 3.2 Perimeter Firewall – ASA

The ASA connects the three security zones and controls traffic between them.

Static routing configuration:

```cisco
route INSIDE 192.168.100.0 255.255.255.0 10.10.10.2 1
route OUTSIDE 8.8.8.0 255.255.255.0 20.20.20.2 1
route OUTSIDE 0.0.0.0 0.0.0.0 20.20.20.2 1
```

The ASA uses:

- R1 as the next hop toward the internal LAN.
- ISP as the next hop toward the simulated Internet.
- A default route toward ISP for destinations not otherwise known.

### 3.3 ISP Router

The ISP router connects the ASA to the simulated external network.

Interface addressing:

```cisco
interface GigabitEthernet0/0
 ip address 20.20.20.2 255.255.255.252

interface GigabitEthernet0/1
 ip address 8.8.8.1 255.255.255.0
```

Default route:

```cisco
ip route 0.0.0.0 0.0.0.0 20.20.20.1
```

The ISP router forwards traffic for networks outside its directly connected network toward the ASA.

## 4. INSIDE-to-DMZ Communication

Example: an INSIDE client accesses the web server at `172.16.10.9`.

Traffic path:

1. The client sends traffic to its default gateway, R1 (`192.168.100.1`).
2. R1 forwards the packet toward its default next hop, ASA (`10.10.10.1`).
3. The ASA checks its routing table and identifies the DMZ as the directly connected destination network.
4. The ASA evaluates the inbound INSIDE ACL, `INSIDE_IN`.
5. If permitted, the packet is forwarded to WEB-SRV through the DMZ interface.
6. The response returns through the ASA and is evaluated against the applicable DMZ inbound policy.

The ASA does not need a static route to the DMZ because `172.16.10.0/28` is directly connected.

## 5. INSIDE-to-OUTSIDE Communication

Example: an INSIDE client pings the simulated external host `8.8.8.8`.

Traffic path:

1. The client forwards the packet to R1.
2. R1 forwards it to the ASA.
3. The ASA evaluates the `INSIDE_IN` ACL.
4. The ASA applies Dynamic PAT using the OUTSIDE interface address `20.20.20.1`.
5. The translated packet is forwarded to ISP (`20.20.20.2`).
6. ISP forwards it to the destination host in `8.8.8.0/24`.
7. The reply returns through ISP to the ASA.
8. The ASA uses the translation information and applicable ACL policy to process the return traffic.
9. The packet is forwarded toward R1 and then to the original client.

## 6. DMZ-to-OUTSIDE Communication

Example: WEB-SRV (`172.16.10.9`) pings `8.8.8.8`.

Traffic path:

1. WEB-SRV sends the packet to its default gateway, ASA (`172.16.10.1`).
2. The ASA evaluates the applicable DMZ inbound ACL.
3. The ASA applies Dynamic PAT using its OUTSIDE interface address.
4. The packet is forwarded to ISP.
5. ISP delivers the packet to the simulated external host.
6. The reply returns through ISP and ASA.
7. The ASA processes the return traffic and forwards it to WEB-SRV.

## 7. Routing and Connectivity Verification

Useful commands:

### R1

```cisco
show ip interface brief
show ip route
show ip route static
```

### ISP

```cisco
show ip interface brief
show ip route
show ip route static
```

### ASA

```cisco
show interface ip brief
show route
show xlate
show nat
```

### End Devices

Connectivity tests:

```text
ping 192.168.100.1
ping 172.16.10.9
ping 172.16.10.7
ping 8.8.8.8
```

The tests should be interpreted according to the security policy. A failed ping does not automatically indicate a routing problem; the firewall ACL may intentionally block the traffic.

## 8. Important Design Notes

- R1 is the default gateway for INSIDE clients.
- ASA is the default gateway for DMZ servers.
- ISP is the default gateway for hosts in the simulated Internet network.
- ASA performs NAT for INSIDE and DMZ networks.
- The `8.8.8.0/24` network is a simulated Packet Tracer network, not the real public Internet.
- Successful routing does not guarantee successful communication: ACLs and NAT must also permit the traffic.

## 9. Summary

The routing design provides connectivity between the three network zones while keeping security enforcement centralized on the ASA.

R1 handles internal LAN routing and DHCP relay, ISP provides external network connectivity, and ASA controls inter-zone traffic through routing, ACLs, and Dynamic PAT.
