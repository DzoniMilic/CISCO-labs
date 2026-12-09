# NAT and PAT Verification

## 1. Purpose

This document records the verification of Dynamic PAT configured on the Cisco ASA 5506-X firewall.

The objective is to confirm that both INSIDE and DMZ networks can use the ASA OUTSIDE interface address when communicating with the simulated external network.

## 2. NAT Configuration Overview

Two Dynamic PAT rules are configured.

### INSIDE Network

```cisco
object network INSIDE-OUT
 subnet 192.168.100.0 255.255.255.0
 nat (INSIDE,OUTSIDE) dynamic interface
```

### DMZ Network

```cisco
object network DMZ-OUT
 subnet 172.16.10.0 255.255.255.240
 nat (DMZ,OUTSIDE) dynamic interface
```

Both rules use the ASA OUTSIDE interface address:

`20.20.20.1`

## 3. Verification Using show nat

Command:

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

### Interpretation

- The DMZ PAT rule processed traffic.
- The INSIDE PAT rule processed traffic.
- `translate_hits` records matching translation activity.
- `untranslate_hits` records reverse translation activity.

The counters demonstrate that both configured NAT rules were used during testing.

## 4. Verification Using show xlate

Command:

```cisco
show xlate
```

Observed translation entries included:

```text
INSIDE:192.168.100.104 to OUTSIDE:20.20.20.1

DMZ:172.16.10.9 to OUTSIDE:20.20.20.1
```

### Interpretation

The entries confirm that:

- INSIDE client `192.168.100.104` was translated to `20.20.20.1`.
- DMZ web server `172.16.10.9` was translated to `20.20.20.1`.

Both source networks share the same translated interface address.

## 5. INSIDE PAT Connectivity Test

| Parameter | Value |
|---|---|
| Source host | PC0 |
| Original source IP | 192.168.100.104 |
| Destination | 8.8.8.8 |
| Protocol | ICMP |
| Translated source IP | 20.20.20.1 |
| Result | Successful |

The ICMP test from PC0 to the simulated external host was successful.

The corresponding translation was confirmed using `show xlate`.

## 6. DMZ PAT Connectivity Test

| Parameter | Value |
|---|---|
| Source host | WEB-SRV |
| Original source IP | 172.16.10.9 |
| Destination | 8.8.8.8 |
| Protocol | ICMP |
| Translated source IP | 20.20.20.1 |
| Result | Successful |

The ICMP test from WEB-SRV to the simulated external host was successful.

The corresponding translation was confirmed using `show xlate`.

## 7. Troubleshooting NAT

If a translation is not created, check:

1. Is the source network included in the correct network object?
2. Does the NAT rule reference the correct interfaces?
3. Is the destination reachable according to the ASA routing table?
4. Does the inbound ACL permit the traffic?
5. Is the upstream ISP router configured correctly?
6. Does `show nat` display the expected rule?
7. Does `show xlate` display a translation after generating traffic?

Useful commands:

```cisco
show nat
show xlate
show route
show access-list
```

## 8. NAT and Security Policy

Dynamic PAT provides address translation, but it does not independently authorize traffic.

The ASA ACLs remain responsible for controlling which traffic is permitted.

The lab demonstrates that successful outbound communication requires:

- A valid NAT rule.
- A valid route.
- An ACL permit for the traffic.
- A functioning upstream path.
- Appropriate return traffic handling.

No Static NAT or inbound public service publishing is configured.

## 9. Conclusion

The NAT verification confirmed that Dynamic PAT works for both INSIDE and DMZ networks.

The `show nat` output demonstrated matching translation activity, while `show xlate` confirmed that both networks used the ASA OUTSIDE interface address `20.20.20.1`.

Successful ICMP tests to `8.8.8.8` provided additional evidence of outbound connectivity.

The results confirm the intended PAT behavior in the Packet Tracer lab.
