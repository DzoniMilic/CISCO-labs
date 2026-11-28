# Enterprise Wireless Network Configuration Using Cisco Packet Tracer

## 1. Project Overview
This lab documents the design, configuration, verification, and troubleshooting of a centrally managed enterprise wireless network using **Cisco Packet Tracer**.

The network serves four departments: **IT**, **HR**, **Finance**, and **Management**. Each department operates on a dedicated WLAN and VLAN. A **Wireless LAN Controller (WLC-3504)** centrally manages four lightweight access points (LAPs). A **Cisco 2911 router** provides inter-VLAN routing (*router-on-a-stick*) and DHCP relay services, while a centralized server provides DHCP services.

---

## 2. Project Objectives
* Configure inter-VLAN routing using *router-on-a-stick* and DHCP relay (`ip helper-address`).
* Create and segment VLANs for IT, HR, Finance, and Management.
* Configure trunking and native VLAN alignment across switch, router, WLC, and AP ports.
* Configure a WLC to centrally manage four lightweight access points (LAPs).
* Create separate WLAN profiles and SSIDs mapped to corresponding VLAN interfaces.
* Configure centralized DHCP pools (including Option 43 / WLC Address for AP discovery).
* Verify wireless client association, DHCP addressing, and end-to-end connectivity.
* Document configuration issues, troubleshooting methodology, and lessons learned.

---

## 3. Tools and Technologies
* Cisco Packet Tracer
* Cisco 2911 ISR Router
* Cisco Catalyst 2960-24TT Switch
* Cisco WLC-3504 Wireless LAN Controller
* AIR-CAP3702I-A-K9 Lightweight Access Points
* IEEE 802.1Q VLANs & Trunking
* Router-on-a-Stick & DHCP Relay
* CAPWAP & FlexConnect Local Switching
* WPA2-PSK (AES) Wireless Security

---

## 4. Network Topology

### Devices

| Device | Model | Quantity |
| :--- | :--- | :---: |
| Router | Cisco 2911 | 1 |
| Switch | Cisco Catalyst 2960-24TT | 1 |
| Wireless LAN Controller | Cisco WLC-3504 | 1 |
| Server | Server-PT | 1 |
| Admin PC | PC-PT | 1 |
| Lightweight APs | AIR-CAP3702I-A-K9 | 4 |
| Wireless Tablets | TabletPC-PT | 4 |

### Physical Connections

| Local Interface | Connected Device & Interface | Mode / Role |
| :--- | :--- | :--- |
| Router `Gig0/0` | Server `Fa0` | Routed (`192.168.1.0/24`) |
| Router `Gig0/1` | Switch `Fa0/1` | 802.1Q Trunk (`Native VLAN 50`) |
| Switch `Fa0/2` | WLC `GigabitEthernet1` | 802.1Q Trunk (`Native VLAN 50`) |
| Switch `Fa0/3` | `LAP-PT ADMIN` `Gig0` | 802.1Q Trunk (`Native VLAN 50`) |
| Switch `Fa0/4` | `LAP-PT HR` `Gig0` | 802.1Q Trunk (`Native VLAN 50`) |
| Switch `Fa0/5` | `LAP-PT FIN` `Gig0` | 802.1Q Trunk (`Native VLAN 50`) |
| Switch `Fa0/6` | `LAP-PT IT` `Gig0` | 802.1Q Trunk (`Native VLAN 50`) |
| Switch `Fa0/7` | Admin PC `Fa0` | Access (`VLAN 50`) |

### Topology Diagram
![Network Topology](topology/topology.png)

---

## 5. IP Addressing and VLAN Plan

| Department / Network | VLAN | Network | Default Gateway |
| :--- | :---: | :--- | :--- |
| Server network | — | `192.168.1.0/24` | `192.168.1.1` |
| IT | 10 | `192.168.10.0/24` | `192.168.10.1` |
| HR | 20 | `192.168.20.0/24` | `192.168.20.1` |
| Finance | 30 | `192.168.30.0/24` | `192.168.30.1` |
| Management | 50 | `192.168.50.0/24` | `192.168.50.1` |

### Static & Interface Addresses

| Device / Interface | IP Address | VLAN / Network |
| :--- | :--- | :--- |
| Server | `192.168.1.5/24` | Server network |
| WLC `management` | `192.168.50.5/24` | VLAN 50 (Native / Untagged) |
| WLC `VLAN10` | `192.168.10.7/24` | VLAN 10 |
| WLC `VLAN20` | `192.168.20.7/24` | VLAN 20 |
| WLC `VLAN30` | `192.168.30.7/24` | VLAN 30 |
| WLC `virtual` | `192.0.2.1` | Virtual Interface |
| Admin PC (`PC1`) | `192.168.50.10/24` | VLAN 50 |

---

## 6. WLAN and SSID Plan

| Department | WLAN Profile | SSID | VLAN | Security |
| :--- | :--- | :--- | :---: | :--- |
| IT | `IT-WIFI` | `IT` | 10 | WPA2-PSK (AES) |
| HR | `HR-WIFI` | `HR` | 20 | WPA2-PSK (AES) |
| Finance | `FIN-WIFI` | `FIN` | 30 | WPA2-PSK (AES) |
| Management | `MGT-WIFI` | `ADMIN` | 50 | WPA2-PSK (AES) |

*(Wireless passwords are omitted from this public documentation.)*

---

## 7. Implementation
Full device configurations and setup guides are organized in the `configuration/` directory:
* **Router Configuration:** [`configuration/router.txt`](configuration/router.txt)
* **Switch Configuration:** [`configuration/switch.txt`](configuration/switch.txt)
* **Server Configuration:** [`configuration/server.md`](configuration/server.md)
* **WLC Configuration:** [`configuration/wlc.md`](configuration/wlc.md)
* **Verification Outputs:** [`configuration/verification/`](configuration/verification/)

---

## 8. Verification

| Test | Expected Result | Actual Result |
| :--- | :--- | :--- |
| AP registration with WLC | All four APs register (`Reg` status) | **Passed** |
| WLAN availability | All four SSIDs are broadcast and visible | **Passed** |
| Wireless client DHCP | Each tablet gets an address in its VLAN | **Passed** (`.10.11`, `.20.11`, `.30.11`, `.50.15`) |
| Client-to-gateway ping | Successful | **Passed** |
| Admin PC-to-server ping | Successful (`192.168.50.10` -> `192.168.1.5`) | **Passed** |

---

## 9. Troubleshooting Notes

### Issue 1: APs stopped broadcasting SSIDs and wireless clients failed DHCP (`169.254.x.x`)
* **Symptom:** Disabling *FlexConnect Local Switching* caused APs to stop broadcasting wireless signals. Once re-enabled, tablets associated with SSIDs but failed to receive DHCP leases (`DHCP request failed` / `169.254.x.x`).
* **Investigation:** Inspected traffic in Packet Tracer **Simulation Mode** (`DHCP` and `CAPWAP` filters) and examined PDU OSI layers on `Switch0`. Frames arriving from APs on `Fa0/3` contained `802.1Q` (`Dot1q`) tags and were dropped at Layer 2.
* **Cause:** With **FlexConnect Local Switching** enabled, APs locally tag client traffic with `802.1Q` headers, while switch ports `Fa0/3–Fa0/6` were configured as `access` ports (which drop tagged frames).
* **Resolution:** Kept **FlexConnect Local Switching** and **FlexConnect Local Auth** enabled on all WLANs, and reconfigured switch ports `Fa0/3–Fa0/6` as `802.1Q` trunks with `switchport trunk native vlan 50`.
* **Verification:** DHCP packets traversed the switch, router (`ip helper-address`), and DHCP server cleanly, and all four tablets acquired valid VLAN IP addresses.

### Issue 2: Native VLAN mismatch between Switch, Router, and WLC Management interface
* **Symptom:** Management connectivity and DHCP relay stalled when VLAN 50 tagging was inconsistent across trunk ports.
* **Investigation:** Verified `show interfaces trunk` on the switch, `show running-config` on the router, and the WLC `management` interface configuration.
* **Cause:** Switch ports `Fa0/1` and `Fa0/2` carried VLAN 50 untagged (`native vlan 50`), whereas the WLC `management` interface had VLAN Identifier set to `50` (expecting tagged traffic).
* **Resolution:** Standardized `native vlan 50` on `Fa0/1`, `Fa0/2`, and `Gig0/1.50` (`encapsulation dot1Q 50 native`), and set the WLC `management` interface **VLAN Identifier** to **`0`** (untagged).
* **Verification:** Confirmed successful ICMP reachability between `PC1`, `Router0`, `WLC`, and `Server0`.

### Issue 3: Packet Tracer GUI validation bug on WLC Virtual Interface
* **Symptom:** Modifying the WLC `virtual` interface IP from `1.1.1.1` to `192.0.2.1` via web GUI failed with `ERROR: Port Number : 0 : is an invalid value. Valid range is 1 <> 4`.
* **Cause:** Known Packet Tracer GUI bug where a hidden port parameter defaults to `0`.
* **Resolution:** Updated the address via WLC console CLI using `config interface address virtual 192.0.2.1` and saved with `save config`.
* **Verification:** Confirmed `192.0.2.1` under `CONTROLLER -> Interfaces`.

---

## 10. Key Lessons Learned
* **FlexConnect Switchport Requirements:** When *FlexConnect Local Switching* is enabled, APs tag client frames with `802.1Q` headers, requiring **trunk ports** (with the management VLAN set as native) on switch interfaces connected to APs.
* **End-to-End Native VLAN Consistency:** Every trunk link (`Switch <-> Router`, `Switch <-> WLC`, and `Switch <-> APs`) must agree on whether the management VLAN is tagged or untagged (`VLAN ID 0` on WLC matches the switch's native VLAN).
* **Packet-Level Diagnostics:** Using Simulation Mode to inspect `OSI Model` and `Inbound PDU Details` quickly exposes Layer 2 `Dot1q` drops that are not obvious from interface status outputs alone.

---

## 11. Project Files

| Directory / File | Contents |
| :--- | :--- |
| `README.md` | Project overview, topology plan, verification summary, and troubleshooting log |
| `context/scenario.md` | Lab requirements, business context, and design constraints |
| `configuration/router.txt` | Cisco 2911 CLI running configuration |
| `configuration/switch.txt` | Cisco 2960 CLI running configuration |
| `configuration/server.md` | Server IP and DHCP pool configuration details |
| `configuration/wlc.md` | WLC-3504 interfaces, WLANs, security, and FlexConnect settings |
| `configuration/verification/` | CLI verification outputs (`show ip int brief`, `show int trunk`, `ping` tests) |
| `packet-tracer/` | Saved `.pkt` Cisco Packet Tracer lab file |
| `topology/` | Network topology diagram (`topology.png`) |

---

## 12. Conclusion
This lab successfully implemented a segmented enterprise wireless network using a Cisco WLC-3504, Catalyst 2960 switch, and Cisco 2911 router. All four departments (`IT`, `HR`, `Finance`, and `Management`) were isolated into dedicated VLANs and WLANs with centralized DHCP addressing via router-on-a-stick and DHCP relay. Troubleshooting trunk tagging mismatches and FlexConnect switchport behavior ensured stable, end-to-end wireless client connectivity.

