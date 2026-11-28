# DHCP Server Configuration (`Server0`)

## Network Interface (`Desktop -> IP Configuration`)
* **IPv4 Address:** `192.168.1.5`
* **Subnet Mask:** `255.255.255.0`
* **Default Gateway:** `192.168.1.1`

## DHCP Pools (`Services -> DHCP -> Service: On`)

| Pool Name | Default Gateway | Start IP Address | Subnet Mask | WLC Address (Option 43) |
| :--- | :--- | :--- | :--- | :--- |
| `VLAN10` | `192.168.10.1` | `192.168.10.10` | `255.255.255.0` | `0.0.0.0` |
| `VLAN20` | `192.168.20.1` | `192.168.20.10` | `255.255.255.0` | `0.0.0.0` |
| `VLAN30` | `192.168.30.1` | `192.168.30.10` | `255.255.255.0` | `0.0.0.0` |
| `VLAN50` | `192.168.50.1` | `192.168.50.10` | `255.255.255.0` | `192.168.50.5` |

