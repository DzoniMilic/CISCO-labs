! ============================================================
! Cisco ASA 5506-X
! Hostname: PERIMETER-FW
! ASA Software: 9.6(1)
! Project: ASA Firewall Security Lab
! Platform: Cisco Packet Tracer
!
! Security Zones:
! INSIDE  - 10.10.10.0/30 transit, LAN 192.168.100.0/24
! DMZ     - 172.16.10.0/28
! OUTSIDE - 20.20.20.0/30 transit, LAN 8.8.8.0/24
!
! ============================================================
! 1. HOSTNAME
! ============================================================

hostname PERIMETER-FW

names

! ============================================================
! 2. INTERFACE CONFIGURATION
! ============================================================

interface GigabitEthernet1/1
 nameif INSIDE
 security-level 100
 ip address 10.10.10.1 255.255.255.252
 no shutdown

interface GigabitEthernet1/2
 nameif DMZ
 security-level 70
 ip address 172.16.10.1 255.255.255.240
 no shutdown

interface GigabitEthernet1/3
 nameif OUTSIDE
 security-level 0
 ip address 20.20.20.1 255.255.255.252
 no shutdown

! Unused interfaces

interface GigabitEthernet1/4
 shutdown

interface GigabitEthernet1/5
 shutdown

interface GigabitEthernet1/6
 shutdown

interface GigabitEthernet1/7
 shutdown

interface GigabitEthernet1/8
 shutdown

! ============================================================
! 3. NETWORK OBJECTS AND DYNAMIC PAT
! ============================================================

object network DMZ-OUT
 subnet 172.16.10.0 255.255.255.240
 nat (DMZ,OUTSIDE) dynamic interface

object network INSIDE-OUT
 subnet 192.168.100.0 255.255.255.0
 nat (INSIDE,OUTSIDE) dynamic interface

! ============================================================
! 4. STATIC ROUTING
! ============================================================

route INSIDE 192.168.100.0 255.255.255.0 10.10.10.2 1

route OUTSIDE 8.8.8.0 255.255.255.0 20.20.20.2 1

route OUTSIDE 0.0.0.0 0.0.0.0 20.20.20.2 1

! ============================================================
! 5. ACCESS CONTROL LISTS
! ============================================================

! ------------------------------------------------------------
! DMZ_IN
! Defined but NOT applied to an interface.
! ------------------------------------------------------------

access-list DMZ_IN extended permit udp host 172.16.10.10 any eq bootps
access-list DMZ_IN extended permit udp host 172.16.10.10 any eq bootpc
access-list DMZ_IN extended permit icmp 172.16.10.0 255.255.255.240 8.8.8.0 255.255.255.0
access-list DMZ_IN extended permit icmp 172.16.10.0 255.255.255.240 host 172.16.10.1

! ------------------------------------------------------------
! INSIDE_IN
! Applied inbound on INSIDE interface.
! ------------------------------------------------------------

access-list INSIDE_IN extended permit tcp 192.168.100.0 255.255.255.0 host 172.16.10.9 eq www
access-list INSIDE_IN extended permit tcp 192.168.100.0 255.255.255.0 host 172.16.10.9 eq 443
access-list INSIDE_IN extended permit tcp 192.168.100.0 255.255.255.0 host 172.16.10.7 eq domain
access-list INSIDE_IN extended permit udp 192.168.100.0 255.255.255.0 host 172.16.10.7 eq domain
access-list INSIDE_IN extended permit udp host 192.168.100.1 host 172.16.10.10 eq bootps
access-list INSIDE_IN extended permit icmp 192.168.100.0 255.255.255.0 172.16.10.0 255.255.255.240
access-list INSIDE_IN extended permit icmp 192.168.100.0 255.255.255.0 host 8.8.8.8
access-list INSIDE_IN extended permit tcp 192.168.100.0 255.255.255.0 host 172.16.10.11 eq smtp
access-list INSIDE_IN extended permit tcp 192.168.100.0 255.255.255.0 host 172.16.10.11 eq pop3

! ------------------------------------------------------------
! DHCP_RELAY_IN
! Applied inbound on DMZ interface.
! ------------------------------------------------------------

access-list DHCP_RELAY_IN extended permit udp host 172.16.10.10 host 192.168.100.1 eq bootps
access-list DHCP_RELAY_IN extended permit tcp host 172.16.10.9 eq www 192.168.100.0 255.255.255.0
access-list DHCP_RELAY_IN extended permit icmp host 172.16.10.9 192.168.100.0 255.255.255.0
access-list DHCP_RELAY_IN extended permit udp host 172.16.10.7 eq domain 192.168.100.0 255.255.255.0
access-list DHCP_RELAY_IN extended permit icmp 172.16.10.0 255.255.255.240 host 8.8.8.8
access-list DHCP_RELAY_IN extended permit tcp host 172.16.10.11 eq smtp 192.168.100.0 255.255.255.0
access-list DHCP_RELAY_IN extended permit tcp host 172.16.10.11 eq pop3 192.168.100.0 255.255.255.0
access-list DHCP_RELAY_IN extended permit icmp host 172.16.10.11 192.168.100.0 255.255.255.0

! ------------------------------------------------------------
! OUTSIDE_IN
! Applied inbound on OUTSIDE interface.
! ------------------------------------------------------------

access-list OUTSIDE_IN extended permit icmp host 8.8.8.8 192.168.100.0 255.255.255.0
access-list OUTSIDE_IN extended permit icmp host 8.8.8.8 172.16.10.0 255.255.255.240

! ============================================================
! 6. APPLY ACCESS CONTROL LISTS
! ============================================================

access-group DHCP_RELAY_IN in interface DMZ
access-group INSIDE_IN in interface INSIDE
access-group OUTSIDE_IN in interface OUTSIDE

! ============================================================
! 7. CLASS MAP AND INSPECTION POLICY
! ============================================================

class-map inspection_default
 match default-inspection-traffic

policy-map type inspect dns preset_dns_map
 parameters
  message-length maximum 512

policy-map global_policy
 class inspection_default
  inspect dns preset_dns_map
  inspect ftp
  inspect icmp
  inspect tftp

service-policy global_policy global

! ============================================================
! 8. MANAGEMENT TIMEOUTS
! ============================================================

telnet timeout 5
ssh timeout 5

! ============================================================
! END OF CONFIGURATION
! ============================================================
