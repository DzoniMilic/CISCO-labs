# WLC and ACL Labs

A collection of hands-on networking labs documenting my journey towards mastering **Wireless LAN Controllers (WLCs)** and **Access Control Lists (ACLs)** using **Cisco Packet Tracer**.

---

## About This Repository
This repository contains practical exercises designed to strengthen my understanding of enterprise wireless networking, traffic filtering, network access control, and their implementation in Cisco environments.

Rather than documenting only successful configurations, each lab also highlights real configuration challenges, layer-by-layer troubleshooting processes, mistakes, and key lessons learned.

---

## Lab Index

| # | Lab Title | Focus Areas | Status |
| :---: | :--- | :--- | :---: |
| 01 | [Enterprise Wireless Network Configuration](enterprise-wireless-network/README.md) | WLC-3504, 802.1Q Trunking, Router-on-a-Stick, DHCP Relay, FlexConnect, WPA2-PSK | **Completed** |

*(Additional WLC and ACL labs will be added to this index as they are completed.)*

---

## Repository Structure
Each lab is organized into its own dedicated directory containing:

* **`README.md`**: Complete lab documentation, addressing plan, verification summary, troubleshooting log, and key takeaways.
* **`configuration/`**: Device CLI configurations (`router.txt`, `switch.txt`), setup guides (`server.md`, `wlc.md`), and verification screenshots (`verification/`).
* **`context/`**: Business scenario, technical requirements, and success criteria (`scenario.md`).
* **`packet-tracer/`**: Saved Cisco Packet Tracer `.pkt` project file.
* **`topology/`**: Visual network topology diagram (`topology.png`).

---

## Topics Covered
* Wireless LAN Controller (WLC) initial setup and interface management
* Lightweight Access Point (LAP) CAPWAP discovery and registration
* SSID configuration, VLAN mapping, and WPA2-PSK wireless security
* Wireless integration with 802.1Q trunking, Native VLANs, and Router-on-a-Stick
* FlexConnect Local Switching vs. Central Switching architectures
* Standard, Extended, and Named Access Control Lists (ACLs) *(Upcoming)*
* Network access control, traffic filtering, and policy enforcement *(Upcoming)*
* Packet-level troubleshooting and verification

---

## Tools and Technologies
* **Cisco Packet Tracer**
* **Cisco Wireless LAN Controllers** (`WLC-3504` / `WLC-2504`)
* **Cisco Lightweight Access Points** (`AIR-CAP3702I-A-K9`)
* **Cisco ISR Routers & Catalyst Switches** (`2911`, `2960-24TT`)
* **Markdown & GitHub**

---

## Learning Approach
Every lab follows a structured engineering workflow:
1. **Scenario & Problem Definition** – Defining business and technical requirements.
2. **Design & Addressing** – Planning VLANs, IP subnets, and physical port mappings.
3. **Implementation** – Configuring routers, switches, servers, WLCs, and clients.
4. **Verification** – Validating registration, DHCP leases, and end-to-end reachability.
5. **Troubleshooting & Lessons Learned** – Analyzing packet flow, resolving misconfigurations, and documenting takeaways.
