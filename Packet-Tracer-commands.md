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