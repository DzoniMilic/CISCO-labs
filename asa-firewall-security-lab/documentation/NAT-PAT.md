# Network Address Translation – Dynamic PAT

## 1. Overview

Network Address Translation (NAT) modifies IP address information in packet headers as traffic passes through a network device.

This lab uses Dynamic Port Address Translation (PAT) on the Cisco ASA 5506-X firewall.

PAT allows multiple internal hosts to share a single translated IP address by using different source port numbers or protocol identifiers.

The ASA OUTSIDE interface address is used as the translated address for both the INSIDE and DMZ networks.

## 2. NAT Design

The lab uses Dynamic PAT for two source networks:

| Source Network | Interface | Destination Interface | Translated Address |
|---|---|---|---|
| 192.168.100.0/24 | INSIDE | OUTSIDE | 20.20.20.1 |
| 172.16.10.0/28 | DMZ | OUTSIDE | 20.20.20.1 |

The translated address is the IP address configured on the ASA OUTSIDE interface.

No Static NAT or inbound public web-server publishing is implemented.

## 3. INSIDE Dynamic PAT Configuration

The following network object defines the INSIDE subnet and its NAT rule:

```cisco
object network INSIDE-OUT
 subnet 192.168.100.0 255.255.255.0
 nat (INSIDE,OUTSIDE) dynamic interface
```

This configuration translates traffic originating from the INSIDE network when it exits through the OUTSIDE interface.

## 4. DMZ Dynamic PAT Configuration

The DMZ subnet uses a separate network object:

```cisco
object network DMZ-OUT
 subnet 172.16.10.0 255.255.255.240
 nat (DMZ,OUTSIDE) dynamic interface
```

This allows DMZ servers to initiate permitted outbound connections toward the simulated external network.

## 5. How PAT Works

Example: an INSIDE PC with address `192.168.100.104` sends an ICMP request to `8.8.8.8`.

The ASA translates the source address:

| Before Translation | After Translation |
|---|---|
| 192.168.100.104 | 20.20.20.1 |

The destination remains `8.8.8.8`.

The ASA maintains translation information so that return traffic can be associated with the original internal host.

Multiple hosts can use the same translated IP address because PAT distinguishes their traffic using transport-layer ports where applicable, or protocol-specific identifiers for protocols such as ICMP.

## 6. NAT Verification

### 6.1 show nat

The following command displays configured NAT rules and translation counters:

```cisco
show nat
```

Observed output:

```text
Auto NAT Policies (Section 2)

1 (DMZ) to (OUTSIDE) source dynamic DMZ-OUT interface
  translate_hits = 8, untranslate_hits = 7

2 (INSIDE) to (OUTSIDE) source dynamic INSIDE-OUT interface
  translate_hits = 9, untranslate_hits = 5
```

The counters indicate that both NAT rules have processed traffic.

### 6.2 show xlate

The following command displays active translation entries:

```cisco
show xlate
```

Observed translations included:

```text
INSIDE:192.168.100.104 to OUTSIDE:20.20.20.1

DMZ:172.16.10.9 to OUTSIDE:20.20.20.1
```

These entries confirm that both the INSIDE client and DMZ web server used the ASA OUTSIDE interface address for translation.

## 7. Connectivity Tests

The following tests were performed:

### INSIDE to Simulated Internet

- Source: INSIDE client (`192.168.100.104`)
- Destination: `8.8.8.8`
- Result: Successful ICMP connectivity.
- NAT: Confirmed through `show xlate`.

### DMZ to Simulated Internet

- Source: WEB-SRV (`172.16.10.9`)
- Destination: `8.8.8.8`
- Result: Successful ICMP connectivity.
- NAT: Confirmed through `show xlate`.

## 8. Security Considerations

Dynamic PAT provides outbound address translation, but it does not replace firewall access control.

The ASA ACLs determine which traffic is permitted to enter each interface.

In this lab:

- INSIDE outbound traffic is restricted by `INSIDE_IN`.
- DMZ outbound traffic is restricted by `DHCP_RELAY_IN`.
- Return ICMP traffic from the simulated external host is explicitly permitted by `OUTSIDE_IN`.

The presence of a NAT rule alone does not guarantee connectivity. Routing and ACL policy must also permit the traffic.

## 9. Troubleshooting

If outbound connectivity fails, verify:

1. The source network is included in the correct NAT object.
2. The NAT rule references the correct source and destination interfaces.
3. The ASA has a valid route toward the destination.
4. The relevant inbound ACL permits the traffic.
5. The upstream ISP router has a valid route.
6. Translation entries appear in `show xlate`.
7. NAT counters increase in `show nat` after generating test traffic.

## 10. Summary

Dynamic PAT allows both INSIDE and DMZ networks to share the ASA OUTSIDE interface address when communicating with the simulated external network.

The `show nat` and `show xlate` commands were used to verify the configuration and confirm that translations were created during connectivity tests.

The lab demonstrates that NAT, routing, and firewall ACLs must work together to provide controlled outbound connectivity.
