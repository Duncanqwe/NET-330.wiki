# Lab 9-1: Build a Network Challenge - 1

The network this is based off of:
![image](https://github.com/Duncanqwe/NET-330/assets/70866959/02b7ac67-caf5-462c-8f39-766eadbf4a15)

| Name | Network Address | Subnet Mask | Cidr | Gateways |
| -- | -- | -- | -- | -- |
| BTV to MTL | 172.16.0.0 | 255.255.255.252 | /30 | 172.16.0.1 |
| BTV Core | 172.16.10.0 | 255.255.255.0 | /24 | 172.16.10.1 |
| BTV Users | 172.16.5.0 | 255.255.255.0 | /24 | 172.16.5.1 |
| BTV Data Ctr | 172.16.6.0 | 255.255.255.0 | /24 | 172.16.6.1  |
| MTL Net | 172.16.20.0 | 255.255.255.0 | /24 | 172.16.20.1 |

## BTV-Router
```
enable
config t
hostname BTV-Router
interface FastEthernet 0/0
ip address 172.16.10.1 255.255.255.0
no shutdown
interface Serial 0/1/0
ip address 172.16.0.1 255.255.255.252
no shutdown
router ospf 1
default-information originate
network 172.16.10.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
exit
exit
copy run start
```

## BTV-Multilayer-Switch
```
enable
config t
hostname BTV-Multiplayer-Switch
vlan 20
name users
vlan 25
name DC
ip routing
interface vlan 1
no shutdown
interface vlan 20
no shutdown
ip address 172.16.5.1 255.255.255.0
interface vlan 25
no shutdown
ip address 172.16.6.1 255.255.255.0
interface vlan 10
no shutdown
ip address 172.16.10.2 255.255.255.0
interface range FastEthernet 0/2
switchport access vlan 20
interface range FastEthernet 0/6
switchport access vlan 25
interface range FastEthernet 0/1
switchport access vlan 10
router ospf 1
network 172.16.5.0 0.0.0.255 area 0
network 172.16.6.0 0.0.0.255 area 0
network 172.16.10.0 0.0.0.255 area 0
exit
exit
copy run start
```

## MTL-Router
```
enable
config t
hostname MTL-Router
interface FastEthernet 0/0
ip address 172.16.20.1 255.255.255.0
no shutdown
exit
interface Serial 0/1/0
ip address 172.16.0.2 255.255.255.252
no shutdown
exit
router ospf 1
network 172.16.20.0 0.0.0.255 area 0
network 172.16.0.0 0.0.0.3 area 0
exit
exit
copy run start
```