# Network Design Scenario & Business Requirements

## 1. Business Context
A mid-sized enterprise is upgrading its branch office network infrastructure to provide secure, centrally managed wireless connectivity across four operational departments: **IT**, **Human Resources (HR)**, **Finance**, and **Management**.

Previously, wireless access relied on standalone access points without centralized control or proper traffic segmentation. To improve security, scalability, and ease of administration, the organization is deploying a controller-based wireless architecture using a **Cisco WLC-3504** and **Lightweight Access Points (LAPs)**.

---

## 2. Technical Requirements

### Network Segmentation & Addressing
* **Department Isolation:** Each department must be isolated into its own Layer 2 VLAN and Layer 3 IPv4 subnet to prevent unauthorized cross-departmental broadcast traffic and simplify future security policy enforcement:
  * **IT:** VLAN 10 (`192.168.10.0/24`)
  * **HR:** VLAN 20 (`192.168.20.0/24`)
  * **Finance:** VLAN 30 (`192.168.30.0/24`)
  * **Management & Infrastructure:** VLAN 50 (`192.168.50.0/24`)
* **Centralized Services:** A dedicated server (`192.168.1.5/24`) resides in an isolated server subnet (`192.168.1.0/24`) and must provide dynamic IP addressing (DHCP) for all wireless clients and infrastructure access points.

### Routing & Switching
* **Inter-VLAN Routing:** A single Cisco 2911 router must handle inter-VLAN routing using a *router-on-a-stick* configuration over an IEEE 802.1Q trunk link.
* **DHCP Relay:** Because the DHCP server resides in a separate subnet, the router must forward DHCP broadcast requests from all client and management VLANs using DHCP relay (`ip helper-address`).
* **Trunking & Native VLAN Alignment:** All trunk links connecting the switch to the router, WLC, and FlexConnect-enabled APs must consistently use **VLAN 50** as the native (untagged) management VLAN.

### Wireless Architecture & Security
* **Centralized Management:** All four lightweight access points must automatically discover and register with the WLC (`192.168.50.5`) via CAPWAP using DHCP Option 43 (WLC Address).
* **Dedicated SSIDs:** Each department must connect to a dedicated SSID (`IT`, `HR`, `FIN`, `ADMIN`) mapped to its corresponding dynamic VLAN interface on the WLC.
* **Wireless Security:** All WLANs must be secured using **WPA2-PSK with AES encryption**.
* **Local Switching:** Access points operate in **FlexConnect Local Switching** mode, locally tagging client frames with 802.1Q VLAN headers before forwarding them to the distribution switch.

---

## 3. Success Criteria
The deployment is considered complete and operational when:
1. All four lightweight access points register cleanly with the WLC-3504.
2. Wireless clients associate with their respective department SSIDs using WPA2-PSK authentication.
3. Every wireless client dynamically obtains an IPv4 address, subnet mask, and default gateway belonging to its assigned VLAN.
4. End-to-end Layer 3 reachability is verified from wireless clients to their default gateways, the centralized DHCP server, and the management workstation.

