**In this module, we will be deploying linux servers directly to a DHCP enabled Blue4 LAN, adjusting network configurations similarly to the way we provisioned VyOS.**

## Configuring DHCP on VyOS
For the Linux servers that we will host the later on the lab, we need to have `blue4-fw` begin hosting a DHCP pool for them to pull from. This will be done through Ansible, however we first need to set a static route for our 480-WAN network to reach Blue4. This can be done with these commands on 480-fw4:
1. `set protocols static route 10.0.5.0/24 next-hop 10.0.17.200`
1. `commit`
1. `save`

As for configuring DHCP on VyOS, it could easily be done directly on the machine, but we will deploy it using [this playbook] and this [inventory file].