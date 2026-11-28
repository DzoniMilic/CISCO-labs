# Wireless LAN Controller Configuration (`WLC-3504`)

## 1. Controller Interfaces (`CONTROLLER -> Interfaces`)

| Interface Name | Type | VLAN ID | Port | IP Address | Netmask | Gateway | Primary DHCP |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- | :--- |
| `management` | Static | `0` | `1` | `192.168.50.5` | `255.255.255.0` | `192.168.50.1` | `192.168.1.5` |
| `VLAN10` | Dynamic | `10` | `1` | `192.168.10.7` | `255.255.255.0` | `192.168.10.1` | `192.168.1.5` |
| `VLAN20` | Dynamic | `20` | `1` | `192.168.20.7` | `255.255.255.0` | `192.168.20.1` | `192.168.1.5` |
| `VLAN30` | Dynamic | `30` | `1` | `192.168.30.7` | `255.255.255.0` | `192.168.30.1` | `192.168.1.5` |
| `virtual` | Static | N/A | N/A | `192.0.2.1` | — | — | — |

### CLI Override for Virtual Interface
```text
config interface address virtual 192.0.2.1
save config
```

## 2. WLAN Profiles (`WLANs`)

| Profile Name | SSID | Status | Interface | Layer 2 Security | FlexConnect Settings |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `IT-WIFI` | `IT` | Enabled | `VLAN10` | WPA2-PSK (AES) | Local Switching & Local Auth: **Enabled** |
| `HR-WIFI` | `HR` | Enabled | `VLAN20` | WPA2-PSK (AES) | Local Switching & Local Auth: **Enabled** |
| `FIN-WIFI` | `FIN` | Enabled | `VLAN30` | WPA2-PSK (AES) | Local Switching & Local Auth: **Enabled** |
| `MGT-WIFI` | `ADMIN` | Enabled | `management` | WPA2-PSK (AES) | Local Switching & Local Auth: **Enabled** |
