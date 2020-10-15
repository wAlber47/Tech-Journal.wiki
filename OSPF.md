In order to configure OSPF you need to create an OSPF instance on each router interface.
* Create an OSPF instance with `router ospf <instance-#>`. Make sure you do this on each Router.
* `(config-router)# network <network-address> <wildcard-mask> area <area-#>`. You need to do this for each subnet on your network.
