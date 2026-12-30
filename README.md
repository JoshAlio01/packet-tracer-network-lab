# Network Simulation
Departmental network design and configuration in Cisco Packet Tracer
Prepared by: Joshua Alimikhena, B.Eng. Telecommunications Engineering, AFIT Kaduna

## 1. Project Objective
Design and simulate a departmental network infrastructure for a satellite ground station using Cisco Packet Tracer. Each department is placed on its own VLAN for traffic separation, and a single router provides inter-VLAN routing and automatic IP addressing through DHCP.
### Skills demonstrated
- VLAN design, creation and access-port assignment on Cisco 2960 switches
- 802.1Q trunking between switches
- Router-on-a-stick inter-VLAN routing on a Cisco 2911 router
- DHCP addressing per VLAN, and verification with show commands

## 2. Network Summary

| VLAN | Department | Subnet | Gateway | Access Ports (SW1) |
| :--- | :--- | :--- | :--- | :--- |
| 20 | Guest | `192.168.10.0/25` | `192.168.10.1/25` | `Fa0/3` |
| 10 | Staff | `192.168.10.128/26` | `192.168.10.129/26` | `Fa0/2` |
| 30 | Internal | `192.168.10.192/26` | `192.168.10.193/26` | `Fa0/4` |

## 3. Subnet Calculation
**Network:** `192.168.10.0/24`

**Guest (100 users):**
- `100 + 2 = 102` (total users)
- So we use `128` as the closest `2` power to `102`
- Log2`(128)` = `7`
- Subnet mask = `32 - 7 = 25`
- **Network:** `192.168.10.0/25 - 192.168.10.127/25`

**Staff (62 users):**
- `62 + 2 = 64`
- Log2(64) = 6
- Subnet mask = `32 - 6 = 26`
- **Network:** `192.168.10.128/26 - 192.168.10.191/26`

**Internal (38 users):**
- `38 + 2 = 40`
- So we use 64 as the closest 2 power to `40`
- Log2(64) = 6
- Subnet mask = `32 - 6 = 26`
- **Network:** `192.168.10.192/26 - 192.168.10.255/26`

## 4. Configuration Stages
**Configure Switch 1 (SW1)**
***Configuration**
```ios
enable
configure terminal
vlan 10
 name Staff
vlan 20
 name Guest
vlan 30
 name Internal
end
show vlan brief
```

**Verification (show vlan brief)**
| VLAN | Name | Status | Ports |
| :--- | :--- | :--- | :--- | 
| 1 | default | active | Fa0/1-Fa0/24, Gig0/1, Gig0/2 | 
| 10 | Staff | active |  | 
| 20 | Guest | active |  | 
| 30 | Internal | active |  | 
| 1002 | fddi-default | active | | 
| 1003 | token-ring-default | active | |
| 1004 | fddinet-default | active | |
| 1005 | trnet-default | active | |

## Stage 2: VLAN Port Assignment on SW1
Access ports were assigned to their departmental VLANs, one port per VLAN.

**Configuration**
```ios
enable
configure terminal
interface range fa0/2
 switchport mode access
 switchport access vlan 10
 exit
interface range fa0/3
 switchport mode access
 switchport access vlan 20
 exit
interface range fa0/4
 switchport mode access
 switchport access vlan 30
 exit
```

**Verification (show vlan brief)**
| VLAN | Name | Status | Ports |
| :--- | :--- | :--- | :--- | 
| 1 | default | active | Fa0/1, Fa0/5-24, Gig0/1, Gig0/2 | 
| 10 | Staff | active | Fa0/2 | 
| 20 | Guest | active | Fa0/3 | 
| 30 | Internal | active | Fa0/4 | 
| 1002 | fddi-default | active | | 
| 1003 | token-ring-default | active | |
| 1004 | fddinet-default | active | |
| 1005 | trnet-default | active | |

## Stage 3: Trunk Links
Connect SW1 to Router 1 and trunk vlan 10-30 to the router using Gig0/0 (router) to Gig0/1 (SW1)

**On SW1**
```ios
enable
configure terminal
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
end
show interfaces trunk
```

Note: if nothing shows in show interface trunk go on router CLI:
**Configuration**
```ios
interface g0/0
 no shutdown
 exit
```

**Verification (show interfaces trunk)**
```ios
Port    Mode  Encapsulation  Status    Native vlan
Gig0/1  on    802.1q         trunking  1
 
Port    Vlans allowed on trunk
Gig0/1  10,20,30
 
Port    Vlans allowed and active in management domain
Gig0/1  10,20,30
 
Port    Vlans in spanning tree forwarding state and not pruned
Gig0/1  none
```

## Stage 4: Router-on-a-Stick Inter-VLAN Routing
One physical router interface (g0/0) carries all VLANs through 802.1Q subinterfaces, each acting as the default gateway for its department. This allows one router to handle all VLANs, so a device in the Staff can reach one Internal through its own gateway.

**Configuration**
```ios
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.129 255.255.255.192
 exit
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.10.1 255.255.255.128
 exit
interface g0/0.30
 encapsulation dot1Q 30
 ip address 192.168.10.193 255.255.255.192
 exit
 ```
 
**Verification (show ip interface brief)**
```ios
Interface              IP-Address   	OK? Method Status                Protocol
GigabitEthernet0/0     unassigned   	YES manual up                    up
GigabitEthernet0/0.10  192.168.10.129  YES manual up                    up
GigabitEthernet0/0.20  192.168.10.1    YES manual up                    up
GigabitEthernet0/0.30  192.168.10.193  YES manual up                    up
GigabitEthernet0/1     unassigned   	YES unset  administratively down down
GigabitEthernet0/2     unassigned   	YES unset  administratively down down
```

## Stage 5: DHCP Setting
We need to set dhcp for both guest and staff vlan, as Internal consist of servers with static ip address so no need for dhcp

```ios
ip dhcp excluded-address 192.168.10.129
ip dhcp excluded-address 192.168.10.1
ip dhcp pool STAFF
 network 192.168.10.128 255.255.255.192
 default-router 192.168.10.129
 dns-server 8.8.8.8
 exit
ip dhcp pool GUEST
 network 192.168.10.0 255.255.255.128
 default-router 192.168.10.1
 dns-server 8.8.8.8
 end
write memory
```

## Stage 6: Guest Wi-Fi / Visitor Wing Switch Uplink
A switch serving each department was connected through a trunk uplink on Fa0/1 carrying VLAN 20, with ports Fa0/2 to Fa0/15 assigned to VLAN 20.

**Configuration**
```ios
enable
configure terminal
vlan 20
 name Guest
 exit
interface fa0/1
 switchport mode trunk
 switchport trunk allowed vlan 20
 no shutdown
 exit
interface range fa0/2-15
 switchport mode access
 switchport access vlan 20
 no shutdown
end
show vlan brief
```

**Verification (show vlan brief)**
| VLAN | Name | Status | Ports |
| :--- | :--- | :--- | :--- | 
| 1 | default | active | Fa0/16-24, Gig0/1, Gig0/2 | 
| 20 | Guest | active | Fa0/2-15 | 
| 1002 | fddi-default | active | | 
| 1003 | token-ring-default | active | |
| 1004 | fddinet-default | active | |
| 1005 | trnet-default | active | |

## Stage 7: Access Control List
To maintain security boundaries and segregate external users, an extended access control list named BLOCK_GUESTS was implemented inbound on subinterface g0/0.20. This configuration restricts hosts within the Guest subnetwork (192.168.10.0/25) from initiating communication with the Staff subnetwork (192.168.10.128/26) or the Internal domain (192.168.10.192/26), while allowing all standard traffic flow.

 ```ios
configure terminal
ip access-list extended BLOCK_GUESTS
 deny ip 192.168.10.0 0.0.0.127 192.168.10.128 0.0.0.63
 deny ip 192.168.10.0 0.0.0.127 192.168.10.192 0.0.0.63
 permit ip any any


interface gig0/0.20
 ip access-group BLOCK_GUESTS in
end
write memory
```

## Verification & Testing
DHCP Test for Vlan 10 & 20
![Guest DHCP Test](assets/dhcp-Guest.png)
Shows the dhcp config of a laptop in Guest section
![Staff DHCP Test](assets/DHCP-Staff.png)
Shows the dhcp config of a laptop in Staff section

Connectivity test between Staff and Internal
![Staff to Internal Ping](assets/S-Ping.png)
Shows a successful ping from pc in Staff to Server in Internal

ACL Test
![ACL Block Test](assets/BLOCK-GUESTS.png)
Shows a failed ping from laptop in Guest to Server in Internal due to ACL BLOCK_GUESTS 


TOPOLOGY
![Network Topology](assets/Topology.png)


## Lab File
- Packet Tracer topology: [Download `.pkt` file](assets/hotel.pkt)
