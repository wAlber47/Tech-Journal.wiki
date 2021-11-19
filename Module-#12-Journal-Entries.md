**This focuses on the creation of a Home Penetration Testing environment. It will be a direct copy of the environment that we use in class. It is extremely helpful to have the means to investigate malware, vulnerabilities and practice your penetration testing in a controlled lab environment. By completing this, we will have the means to continue exploring the methods and use cases that are used in the real world.**

It is important to know that in order to replicate this, you will need access to a system with at least **16 GB of RAM** and about **100 GB of spare space**. 

## VMWare
Download, install, and update **VMWare Workstation Pro 16**.

Download these **ISO files** to use:
* [CentOS](https://vault.centos.org/6.5/isos/x86_64/CentOS-6.5-x86_64-bin-DVD1.iso)
* [xUbuntu](https://mirror.us.leaseweb.net/ubuntu-cdimage/xubuntu/releases/21.04/release/xubuntu-21.04-desktop-amd64.iso)
* [Kali](https://cdimage.kali.org/kali-2021.3/kali-linux-2021.3-installer-amd64.iso)
* [VyOS](https://cdn.vyos.io/1.3.0-epa1/generic-iso/3afb0289-7d86-55f9-9bc4-6567b0f4912a/vyos-1.3.0-epa1-amd64.iso)

### Virtual Networks
In order to fully make this Penetration Testing lab, we need to edit the **Virtual Networks**. To do this, go to **Edit** -> **Virtual Network Editor**.

Next, I changed my **NAT network's subnet** to  `192.168.47.0`. However, this can be any subnet range that you want. 

After this, create these **new VM Networks**:
* **VMnet4**
    * Subnet IP: 10.0.4.0/24
    * **Uncheck** "Connect a host virtual adapter to this network
    * **Uncheck** "Use local DHCP service to distribute IP address to VMs"
* **VMnet5**
    * Subnet IP: 10.0.5.0/24
    * **Uncheck** "Connect a host virtual adapter to this network
    * **Uncheck** "Use local DHCP service to distribute IP address to VMs"
* **VMnet6**
    * Subnet IP: 10.0.6.0/24
    * **Uncheck** "Connect a host virtual adapter to this network
    * **Uncheck** "Use local DHCP service to distribute IP address to VMs"

After configuring the Virtual Networks, your **Virtual Network Editor** should look like this:

![image](https://user-images.githubusercontent.com/31737046/142663997-1799426a-7710-414b-9dc8-d5a62b7fc514.png)

Make sure that the **Virtual Machine** default location is set in **Edit** -> **Preferences**. As well setting the **Default Hardware Capability** to one version back, (Workstation 15.x).

## Kali
### Kali Base
After completing the steps above, we can create a Kali VM on the NAT interface. The **software/hardware specifications** for this machine will be as follows:
* **Guest OS**: Linux - Ubuntu 64-bit
* **Disk Capacity**: 40.0 GB - Split Disk
* **Memory**: 4 GB
* **Processors**: 2
* **New CD/DVD**: Kali ISO
* **Network Adapter**: NAT

Once configured, we can **boot** up the Virtual Machine and begin installing the **Operating System**. Follow the defaults in the installation.

When setting the **new user**, set it as "deployer", with a strong password.

For partitioning disks, select the defaults and continue with **Installing the Base System**. Continue following the **defaults** until installation in finished.

Once the **Operating System boots**, it will generate a lot of things that we do not want for a **base virtual machine**. Go to the **Power Settings** and select **Power Off**, and this Virtual Machine will never get powered on again. 

### Kali Lab
We will create a **linked clone** of this Virtual Machine that will run as the **daily machine**. Right click on `kali-base` and go to **Manage** -> **Clone**. Select the configuration options that make the new virtual machine a **linked clone**. Finally, name it `kali-lab` and finish the cloning.

Now that the **cloning is complete**, put the `kali-lab` machine in a "Lab" folder and **power it on**. 

If everything was configured properly, it should boot up and allow us to **ping the internet**. Once that is confirmed, we can continue on to setting up VyOS.

## VyOS
This machine/firewall will be the **connector between** our **NAT network** and the **VM Network** that our victim machines will exist on. 

### VyOS Base
The **software/hardware configurations** for this machine will be as follows:
* **Guest OS**: Linux - Debian 10.x 64-bit
* **Disk Capacity**: 8.0 GB - Split Disk
* **Memory**: 1 GB
* **Processors**: 2
* **New CD/DVD**: VyOS ISO
* **Network Adapter**: NAT

Once configured, we can **boot** up the Virtual Machine and begin installing the **Operating System**. It should come up fairly quickly. **Default login** will be `vyos`/`vyos`. 

Keep in mind, this **system is running in memory** only, we have to install the Operating System to the hard drive by running `install image` and following the defaults.

After completing, `reboot` the machine and log in with the **new credentials**.

VyOS commonly has **issues with cloning**, mostly due to the MAC addresses and **getting DHCP addresses**. In order to fix this, we are going to **delete these addresses** from the system. These commands should fix that:
* `delete interfaces ethernet eth0 hw-id`
* `delete interfaces ethernet eth1 hw-id`
* `commit`
* `save`

Next, **power off**, **remove the CD/DVD**, and take a **base snapshot** of the machine. 

### VyOS Lab
We are creating the clone from a **snapshot** rather than from the state of an existing machine.

Open up the **Clone Virtual Machine Wizard** for `vyos-base`, and choose **existing snapshot**. It will still be a **linked clone**, and it will be named `vyos-lab`. Once cloning is **complete**, we can boot the machine and begin configuring the machine.

### Adapter Configuration
For this machine, we have **two network adapters**. Their configuration will look like this:
* **eth0**
    * Network Adapter: NAT
    * IP Address: 192.168.47.10

* **eth1**
    * Network Adapter: VMnet5
    * IP Address: 10.0.5.2

Head to the VyOS configuration state, using `config`, and enter these commands:
```
# Configuring Interfaces
set interfaces ethernet eth0 description "NAT on VMNET0"
set interfaces ethernet eth0 address 192.168.47.10/24
set interfaces ethernet eth1 description "RANGE on VMNET5"
set interfaces ethernet eth1 address 10.0.5.10/24

# Setting Gateway Address
set protocols static route 0.0.0.0/24 next-hop 192.168.47.2

# Setting DNS
set system name-server 192.168.47.2

# Setting SSH
set service ssh listen-address 192.168.47.10

commit
save
exit
```

Assuming everything was configured correctly, `vyos-lab` should be able to **ping google.com**. The interfaces should be configured to look like this:

![image](https://user-images.githubusercontent.com/31737046/142671599-a783c77b-6445-4bf5-bc66-c12f1f0c28e7.png)

## CentOS
This will be our **vulnerable machine** on the network. 

### CentOS Base
The **software/hardware configurations** for this machine will be as follows:
* **Guest OS**: Linux - CentOS 6 64-bit
* **Name**: centos6.5-base
* **Disk Capacity**: 20.0 GB - Split Disk
* **Memory**: 1 GB
* **Processors**: 1
* **New CD/DVD**: CentOS ISO
* **Network Adapter**: VMnet5

Once configured, we can **boot** up the Virtual Machine and begin installing the **Operating System**. Follow the defaults in the installation. We can skip the **media tests** and ignore the **error message**.

When it prompts for **"Which type of installation would you like?"** we can choose the **Use All Space** option.

For the **Installation Type**, choose Web Server and select **Customize Now**. For the custom applications, select **Development** -> **Development Tools**, **Server Platform Development**. 

Let the **installation finish**, then **reboot the system**.

Once logged in, create a **new root user** named `deployer`. 

Since this is an old operating system, we have to modify `sudoers` in order to utilize the `wheel group`. Run `nano /etc/sudoers` and **uncomment** the line that "Allows people in wheel group to run all commands".

Similar to the VyOS install, we need to **remove MAC addresses and UID** from the system. Modify the `/etc/sysconfig/network-scripts/ifcfg-eth0` to look as follows:

![image](https://user-images.githubusercontent.com/31737046/142677569-6d25744d-1050-48ee-b864-9ece42c5b9a9.png)

We also need to remove `/etc/udev/rules.d/70-persistent-net.rules` as that also contains the MAC address.

Next, we will install VMWare Tools. First, select **Install VMWare Tools...** from the Virtual Machine settings. Then, mount it using `mount /dev/cdrom /mnt`. After that, copy the **tar.gz** file to the `/tmp` directory. After that use `tar xf <file>` to unzip the directory. Head into that directory and `chmod +x vmware-install.pl`. Finally, run the script using `./vmware-install.pl` and select **all the defaults** besides **sharing folders** and **enabling copy+paste**. 

This may take a minute, once it's complete, run `shutdown -h now` to **power off** the virtual machine. **Remove the ISO** and take a **Base Snapshot**.

### CentOS Lab
We are creating the clone from a **snapshot** rather than from the state of an existing machine.

Open up the **Clone Virtual Machine Wizard** for `centos6.5-base`, and choose **existing snapshot**. It will still be a **linked clone**, and it will be named `cupcake`. Once cloning is **complete**, we can boot the machine and begin configuring the machine.

**Go into VyOS** and configure the **DHCP Server** with these commands:
```
# DHCP Configuration for VMnet5
set service dhcp-server global-parameters 'local-address 10.0.5.2;'
set service dhcp-server shared-network-name DHCPPOOL authoritative
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 default-router '10.0.5.2'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 dns-server '10.0.5.2'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 domain-name 'range.local'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 lease '86400'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 range POOL1 start '10.0.5.50'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 range POOL1 stop '10.0.5.100'
```

`Cupcake`, once restarted, should receive the `10.0.5.50` address. 

## VPN Connectivity
In order to allow **Kali** to talk to the **Cupcake**, we will use Wireguard to configure a VPN.

### Wireguard Installation
Run `sudo apt install wireguard` to install the service. 

Then **navigate** to the `/etc/wireguard` directory. Once in there, run `umask 077` to change the way files are created.

### Kali Keypair
To **create a keypair** on Kali, run:

 `wg genkey | tee privatekey | wg pubkey > publickey`

### VyOS Keypair
To **create a keypair** on VyOS, run:
```
generate wireguard default-keypair
configure
set interfaces wireguard wg0 private-key default

# Create a Peer
set interfaces wireguard wg0 address '10.0.99.1/24'
set interfaces wireguard wg0 peer vilhelm allowed-ips '10.0.99.100/32'
set interfaces wireguard wg0 peer vilhelm <pubkeykey>
set interfaces wireguard wg0 port '51820'
commit
save
exit

# Display VyOS Public Key
show interfaces wireguard wg0 public-key
```

### Kali wg0 Configuration
**After creating the peer and getting VyOS's public key create a `wg0.conf` file.** Add this content inside the file:
```
[Interface]
PrivateKey = <kaliprivatekey>
Address = 10.0.99.100/24
[Peer]
PublicKey = <vyospublickey>
EndPoint = 10.0.47.10:51820
AllowedIPs = 10.0.99.1/32, 10.0.5.0/24
```

Once that **file is created**, run `sudo wg-quick up wg0`.

This should create the wg0 interface and allow you to SSH to Cupcake.

![image](https://user-images.githubusercontent.com/31737046/142685874-3077c133-a623-43de-8bb2-9f79bd9a56e2.png)

**The Penetration Testing Home Range is completely configured. From here we can add more vulnerable machines and continue practicing ethical hacking techniques within a closed environment.**