**In this module, we will be deploying linux servers directly to a DHCP enabled Blue4 LAN, adjusting network configurations similarly to the way we provisioned VyOS.**

## Configuring DHCP on VyOS
For the Linux servers that we will host the later on the lab, we need to have `blue4-fw` begin hosting a DHCP pool for them to pull from. This will be done through Ansible, however we first need to set a static route for our 480-WAN network to reach Blue4. This can be done with these commands on 480-fw4:
1. `set protocols static route 10.0.5.0/24 next-hop 10.0.17.200`
1. `commit`
1. `save`

As for configuring DHCP on VyOS, it could easily be done directly on the machine, but we will deploy it using [this playbook](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/vyos-blue.yaml) and this [inventory file](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/inventories/vyos2.yaml).

## Deploying CentOS Systems
Utilizing our `480utils.ps1` script, I created three CentOS linked clones and placed them on the BLUE network. 

Once the systems were initially created, the following files were created on `xubuntu-wan`:
* [CentOS Playbook](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/centos-playbook.yaml)
* [CentOS Inventory](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/inventories/linux.yaml)
* [Jinja Network File](https://github.com/wAlber47/Tech-Journal/blob/master/net480/ansible/files/ifcfg.j2)

These were then run with Ansible to configure the machines for the Blue4 environment. Using the SSH key we generated in the CentOS Inventory file, (`ssh-keygen -t rsa -P <password>`), we can now SSH without a password and elevate to root on all three of these machines.

## Deploying Ubuntu Systems
