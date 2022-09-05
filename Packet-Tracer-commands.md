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