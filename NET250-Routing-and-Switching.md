### **Main Page for Class Documentation**

## Cisco IOS Commands
#### Basics
* `enable` - logs into enable mode
* `configure terminal` - logs into configuration mode
* `exit` - drops down one level
* `<up-arrow>` - displays last entered commands
* `?` - shows all the options that can be used in the current mode
* `<tab>` - autocomplete 
* `copy running-config startup-config` **or** `copy run start` - saves running configuration
* `show mac address-table`
* `enable secret <password>` - sets a required password when going into priviledged mode
* `show int <interface>` - can be used to display the MAC address of the specified virtual interface.

#### Setting Management IP Address
1. `switch(config)# interface vlan1`
1. `switch(config-if)# ip address <ip-address> <subnet-mask>`
1. `switch(config-if)# ip default-gateway <gateway-ip-address>`
1. `switch(config-if)# no shutdown`

#### Remote Configuration Options
* `ip domain-lookup`
* `ip domain-name <domain>`
* `ip name-server <ip-address>`
* `username <user> privilege 15 password 0 <password>` - sets a username/password for remote connections
* `crypto key generate rsa` - generates an RSA key for SSH connections
* `telnet <switch-ip>` - used for telnet connections (must do previous above commands)
* `ssh -l <username> <switch-ip>` - used for SSH connections (must do previous above commands)

## Spanning Tree Protocol Information
* `show spanning tree` - show's spanning tree information
* `show spanning-tree detail` - more detailed spanning tree information (root bridge can be found this way)
* `spanning-tree vlan <vlan-#> priority <low-number>` - set root bridge
* `spanning-tree vlan <vlan-#> root secondary` - set secondary root bridge
* `interface range fastEthernet <port-ranges>` + `spanning-tree portfast` - set up PortFast on a switch

## Packet Tracer
* **Simulation** mode can be triggered in the **bottom right corner**, the **filters** can be adjusted to display only the packets that you wish to see displayed within the model.

## Minicom Configurations/Use
This program can be used to connect to switches through a console connection.
1. From **command terminal** on workstation, type `sudo minicom -s`. This will allow you to set the terminal settings to connect to the Cisco switch.
1. Press "A" to setup which **serial port** to use.  For our systems, it should be `/dev/ttyUSB0`.
1. Press "E" to change **Baud Rate** to 9600.
1. Escape back and press F to turn **off** the **Hardware Flow Control**.
1. Select **Save Setup to DFL**
1. Select **Exit** - this will take you to the normal minicom session and you should be connected to the switch.