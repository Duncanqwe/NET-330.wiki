# FA2022-Final Project Part 1

## VLAN Subnet
| VLAN ID | VLAN Name             | Network Address          | Subnet Mask          | Default Gateway              | IP Range                          |
|---------|-----------------------|--------------------------|----------------------|------------------------------|-----------------------------------|
| 10      | Backbone              | 172.16.0.0/25            | 255.255.255.128      | 172.16.0.1                   | 172.16.0.2 - 172.16.0.126         |
| 20      | Clinic                | 172.16.0.128/22          | 255.255.252.0        | 172.16.0.129                 | 172.16.0.130 - 172.16.3.254       |
| 30      | Guest                 | 172.16.4.0/22            | 255.255.252.0        | 172.16.4.1                   | 172.16.4.2 - 172.16.7.254         |
| 40      | Building-Control      | 172.16.8.0/23            | 255.255.254.0        | 172.16.8.1                   | 172.16.8.2 - 172.16.9.254         |
| 50      | Psych                 | 172.16.10.0/24           | 255.255.255.0        | 172.16.10.1 (East Router)    | 172.16.10.2 - 172.16.10.254       |
| 60      | Counseling            | 172.16.11.0/24           | 255.255.255.0        | 172.16.11.1 (West Router)    | 172.16.11.2 - 172.16.11.254       |
| 70      | Prod-Servers          | 172.16.12.0/24           | 255.255.255.0        | 172.16.12.1                  | 172.16.12.2 - 172.16.12.254       |
| 80      | Dev-Servers           | 172.16.13.0/24           | 255.255.255.0        | 172.16.13.1                  | 172.16.13.2 - 172.16.13.254       |
| 90      | Health-Records        | 172.16.14.0/24           | 255.255.255.0        | 172.16.14.1                  | 172.16.14.2 - 172.16.14.254       |
| 100     | South-Clinic          | 172.16.15.0/24           | 255.255.255.0        | 172.16.15.1                  | 172.16.15.2 - 172.16.15.254       |
| 110     | South-Guest           | 172.16.16.0/24           | 255.255.255.0        | 172.16.16.1                  | 172.16.16.2 - 172.16.16.254       |
| 120     | South-Building-Control| 172.16.17.0/24           | 255.255.255.0        | 172.16.17.1                  | 172.16.17.2 - 172.16.17.254       |
| 130     | North-Clinic          | 172.16.18.0/24           | 255.255.255.0        | 172.16.18.1                  | 172.16.18.2 - 172.16.18.254       |
| 140     | North-Guest           | 172.16.19.0/24           | 255.255.255.0        | 172.16.19.1                  | 172.16.19.2 - 172.16.19.254       |
| 150     | North-Building-Control| 172.16.20.0/24           | 255.255.255.0        | 172.16.20.1                  | 172.16.20.2 - 172.16.20.254       |

## Main Campus
### VLAN Configurations:
```
vlan 10
name Backbone
exit
interface vlan 10
ip address 172.16.0.1 255.255.255.128
no shutdown
exit

vlan 20
name Clinic
exit
interface vlan 20
ip address 172.16.0.129 255.255.252.0
no shutdown
exit

vlan 30
name Guest
exit
interface vlan 30
ip address 172.16.4.1 255.255.252.0
no shutdown
exit

vlan 40
name Building-Control
exit
interface vlan 40
ip address 172.16.8.1 255.255.254.0
no shutdown
exit

vlan 50
name Psych
exit
interface vlan 50
ip address 172.16.10.1 255.255.255.0
no shutdown
exit

vlan 60
name Counseling
exit
interface vlan 60
ip address 172.16.11.1 255.255.255.0
no shutdown
exit

vlan 70
name Prod-Servers
exit
interface vlan 70
ip address 172.16.12.1 255.255.255.0
no shutdown
exit

vlan 80
name Dev-Servers
exit
interface vlan 80
ip address 172.16.13.1 255.255.255.0
no shutdown
exit

vlan 90
name Health-Records
exit
interface vlan 90
ip address 172.16.14.1 255.255.255.0
no shutdown
exit

vlan 100
name South-Clinic
exit
interface vlan 100
ip address 172.16.15.1 255.255.255.0
no shutdown
exit

vlan 110
name South-Guest
exit
interface vlan 110
ip address 172.16.16.1 255.255.255.0
no shutdown
exit

vlan 120
name South-Building-Control
exit
interface vlan 120
ip address 172.16.17.1 255.255.255.0
no shutdown
exit

vlan 130
name North-Clinic
exit
interface vlan 130
ip address 172.16.18.1 255.255.255.0
no shutdown
exit

vlan 140
name North-Guest
exit
interface vlan 140
ip address 172.16.19.1 255.255.255.0
no shutdown
exit

vlan 150
name North-Building-Control
exit
interface vlan 150
ip address 172.16.20.1 255.255.255.0
no shutdown
exit

(Configure trunk ports)

Switch(config)# interface range FastEthernet0/1 - 4
Switch(config-if-range)# switchport mode trunk
Switch(config-if-range)# switchport trunk allowed vlan 10,20,30,40,50,60,70,80,90
Switch(config-if-range)# exit

(Configure other interfaces as necessary)

Switch(config)# exit
Switch# write memory
Switch# exit
```
### Main Campus Border Router (Cisco 2911):
```
interface [ISP Interface]
ip address [ISP Assigned IP] [ISP Assigned Subnet Mask]
no shutdown

interface [Internal Interface]
ip address 152.16.10.1 255.255.255.0
no shutdown
```
### Main Campus Core Switch (Cisco 2960):
```
vlan 10
name Backbone

interface vlan 10
ip address 172.16.0.1 255.255.255.128
no shutdown

(Repeat for VLANs 20, 30, 40, 50, 60, 70, 80, 90)

interface [Interface to West Distribution Switch]
switchport mode trunk
switchport trunk allowed vlan add 10,20,30,40,50,60,70,80,90

interface [Interface to Central Distribution Switch]
switchport mode trunk
switchport trunk allowed vlan add 10,20,30,40,50,60,70,80,90

interface [Interface to East Distribution Switch]
switchport mode trunk
switchport trunk allowed vlan add 10,20,30,40,50,60,70,80,90
```
## Main Campus Distribution Switches (Cisco 3560):
### For West Distribution:
```
vlan 60
name Counseling

interface vlan 60
ip address 172.16.11.1 255.255.255.0
no shutdown

(Repeat for VLANs 10, 20, 30, 40 but do not configure VLANs 50, 70, 80, 90 which are not present in West)

interface [Trunk Port to Core Switch]
switchport mode trunk
switchport trunk allowed vlan add 10,20,30,40,60
```
### For Central Distribution:
```
vlan 70
name Prod-Servers

interface vlan 70
ip address 172.16.12.1 255.255.255.0
no shutdown

(Repeat for VLANs 10, 20, 30, 40, 80, 90)

interface [Trunk Port to Core Switch]
switchport mode trunk
switchport trunk allowed vlan add 10,20,30,40,70,80,90
```
### For East Distribution:
```
vlan 50
name Psych

interface vlan 50
ip address 172.16.10.1 255.255.255.0
no shutdown

(Repeat for VLANs 10, 20, 30, 40 but do not configure VLANs 60, 70, 80, 90 which are not present in East)

interface [Trunk Port to Core Switch]
switchport mode trunk
switchport trunk allowed vlan add 10,20,30,40,50
```
###Edge Switches (Cisco 2960):
```
vlan [VLAN ID]
name [VLAN Name]

interface [Access Port]
switchport mode access
switchport access vlan [VLAN ID]

interface [Trunk Port to Distribution Switch]
switchport mode trunk
switchport trunk allowed vlan add [VLAN List]
```
### Community Hospital South Border/Distribution Router (Cisco 3560):
```
interface [WAN Interface]
ip address 212.232.16.1 255.255.255.0
no shutdown

vlan 100
name South-Clinic

interface vlan 100
ip address 172.16.15.1 255.255.255.0
no shutdown

(Repeat for VLANs 110, 120)

interface [Trunk Port to Edge Switch]
switchport mode trunk
switchport trunk allowed vlan add 100,110,120
```
### Community Hospital North Border/Distribution Router (Cisco 3560):
```
interface [WAN Interface]
ip address 89.25.202.1 255.255.255.0
no shutdown

vlan 130
name North-Clinic

interface vlan 130
ip address 172.16.18.1 255.255.255.0
no shutdown

(Repeat for VLANs 140, 150)

interface [Trunk Port to Edge Switch]
switchport mode trunk
switchport trunk allowed vlan add 130,140,150
```