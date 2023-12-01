* Use `Enable` when you enter a new system and when you see a cmdline starting with >
* Use `Config` when you need to enter configuration mode
* Use `copy run start` to save after you are done in CLI
* Use these steps to assign vlans to a multilayer switch
* `(config)ip routing` (turns on routing on multilayer switches)
* `(config)interface vlan 100` (brings you into vlan interface config mode)
* `(config-if)ip address 10.25.100.1 255.255.255.0` (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)
* NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan
* Use these commands to mass assign vlans to ports
* `(config)interface range FastEthernet 0/x-y` (let's you configure multiple ports at one time)
* `(config-if-range)switchport access vlan x` (defines the vlan for all ports in the range)
* To remove a vlan from a switch run `no interface vlan x`
>* How to set up DHCP on a server under services:
>* Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)
>* Leave DNS at 0.0.0.0
>* Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
>* Subnet Mask for that VLAN- get this correct!
>* Maximum Users - set this close to the requirements in your Subnet Table
TFTP leave at 0.0.0.0
* How to make DHCP broadcast
>* On East-Core-Switch, go into the interface configuration for FacStaff VLAN 100 (config t, interface vlan 100)
*> Use `ip helper-address (ip address)` to provide the IP address of the DHCP server
>* Repeat steps for each user vlan
### How to configure Static NAT
* On router 1
>* `R1(config)#interface fastethernet 0/0`
>* `R1(config-if)#ip address 10.0.0.1 255.0.0.0`
>* `R1(config-if)#no shutdown`
>* `R1(config-if)#exit`
>* `R1(config)#interface serial 0/0/0`
>* `R1(config-if)#ip address 20.0.0.2 255.0.0.0`
>* `R1(config-if)#no shutdown`
>* `R1(config-if)#exit`
* On router 2
>* `R0(config)#interface fastethernet 0/0`
>* `R0(config-if)#ip address 30.0.0.1 255.0.0.0`
>* `R0(config-if)#no shutdown`
>* `R0(config-if)#exit`
>* `R0(config)#interface serial 0/0/0`
>* `R0(config-if)#ip address 20.0.0.1 255.0.0.0`
>* `R0(config-if)#clock rate 64000`
>* `R0(config-if)#bandwidth 64`
>* `R0(config-if)#no shutdown`
>* `R0(config-if)#exit`
* Now configure routing
* On router 1
>* `R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1`
* On router 0
>* `R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2`
* Now set inside and outside on router 1
* On router 1
>* `R1(config)#interface fastEthernet 0/0`
>* `R1(config-if)#ip nat inside`
>* `R1(config-if)#exit`
>* `R1(config)#interface serial 0/0/0`
>* `R1(config-if)#ip nat outside`
>* `R1(config-if)#exit`
* Finally create the static route
>* `R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1`
### Configure PAT
>* `R0(config)#ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0`
>* `R0(config)#access-list 1 permit 192.168.0.0 0.0.0.255`
>* `R0(config)#ip nat inside source list 1 pool test overload`
>* `R1#show ip nat translations`

# Setting up OSPF

Packtracer Network:
![image](https://github.com/Duncanqwe/NET-330/assets/70866959/7163007f-3888-48ac-a24b-98dc17a148a4)

## Subnet
| Name | Address | Subnet Mask | Cidr | Default Gateway | Router as Gateway |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Border Router 1 to Data Center Router 3 | 10.26.1.0 | 255.255.255.248 | 10.26.20.0 | /29 | 10.26.1.1 | Border |
| East Router 2 to Data Center Router 3 | 10.26.1.20 | 255.255.255.252 | 10.26.20.0 | /30 | 10.26.1.21 | East Router |
| West Router 4 to Data Center Router 3 | 10.26.1.32 | 255.255.255.252 | 10.26.20.0 | /30 | 10.26.1.33 | Data Center Router |
| East | 10.26.20.0 | 255.255.255.0 | 10.26.20.0 | /24 | 10.26.20.1 | East Router |
| West | 10.26.40.0 | 255.255.255.0 | 10.26.20.0 | /24 | 10.26.40.1 | West Router |

## Configuration

### Border Router (Network 1):
```
enable
config t
hostname Ethan-Border-Router1
interface GigabitEthernet 0/0
no shutdown
ip address 10.8.1.1 255.255.255.248
exit
router ospf 1
network 10.26.1.0 0.0.0.7 area 0
exit
exit
copy run start
```

### East Router (Network 2)
```
enable
config t
hostname Ethan-East-Router2
interface GigabitEthernet 0/0
no shutdown
ip address 10.26.1.21 255.255.255.252
exit
interface GigabitEthernet 0/1
no shutdown
ip address 10.26.20.1 255.255.255.0
router ospf 1
network 10.26.1.20 0.0.0.3 area 0
network 10.26.20.0 0.0.0.255 area 0
exit
exit
copy run start
```

Data Center (Network 3)
```
enable
config t
hostname Ethan-DataCenter-Router3
interface GigabitEthernet 0/0
no shutdown
ip address 10.26.1.22 255.255.255.252
exit
interface GigabitEthernet 0/1
no shutdown
ip address 10.26.1.33 255.255.255.252
exit
interface GigabitEthernet 0/2
no shutdown
ip address 10.26.1.2 255.255.255.248
exit
router ospf 1
network 10.26.1.0 0.0.0.7 area 0
network 10.26.1.32 0.0.0.3 area 0
network 10.26.1.20 0.0.0.3 area 0
exit
exit
copy run start
```

West Router (Network 4)
```
enable
config t
hostname Ethan-West-Router4
interface GigabitEthernet 0/0
no shutdown
ip address 10.26.1.34 255.255.255.252
exit
interface GigabitEthernet 0/1
no shutdown
ip address 10.26.40.1 255.255.255.0
exit
router ospf 1
network 10.26.1.32 0.0.0.3 area 0
network 10.26.40.0 0.0.0.255 area 0
exit
exit
copy run start
```

# Setting up OSPF Auth

Border Router, East Router, West Router:
```
enable 
config t 
interface GigabitEthernet 0/0 
ip ospf message-digest-key 1 md5 testing 
ip ospf authentication message-digest
exit
exit
copy run start
```

Data Center:
```
enable 
config t 
interface GigabitEthernet 0/0 
ip ospf message-digest-key 1 md5 testing 
ip ospf authentication message-digest 
exit
interface GigabitEthernet 0/1 
ip ospf message-digest-key 1 md5 testing 
ip ospf authentication message-digest 
exit
interface GigabitEthernet 0/2 
ip ospf message-digest-key 1 md5 testing 
ip ospf authentication message-digest
exit
exit
copy run start
```