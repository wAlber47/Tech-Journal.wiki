## Page will contain a running list of useful Cisco commands.

### Lab 2-1: Subnet Design
* Define VLANs for multiple ports at one time:
    * `(config)# interface range FastEthernet 0/x-y` (let's you configure multiple ports at one time)
    * `(config-if-range)# switchport access vlan x` (defines the vlan for all ports in the range)
* To turn on routing on multi-layer switches:
    * `(config)# ip routing`
* Enter VLAN interface config mode:
    * `(config)# interface vlan #`

