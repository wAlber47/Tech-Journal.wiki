## Configuring Machine for Fog
There are some basic things that need to be done prior to installing Fog on the machine. This includes:
* Creating an "fog" **administrator account**
* Setting the **hostname** to "fog"
* Static IP of `10.0.17.5`
* Adding DNS Records for IP Address
* Configuring the Second Disk

### Creating Fog Account
Fairly simple and should be able to do without a guide of sorts, however here are the steps:
1. `sudo adduser fog`
2. `sudo passwd fog`, then enter in new credentials.
3. `sudo usermod -aG wheel fog`

### Setting Hostname
Use `nmtui` to set the hostname to "fog".

### Static IP Addressing
Use `nmtui` to configure as follows:
* **IPv4 Configuration**: Manual
* **Addresses**: 10.0.17.5/24
* **Gateway**: 10.0.17.2
* **DNS Servers**: 10.0.17.4
* **Search Domains**: alber.local

### Adding DNS Records
Fairly simple and should be able to do without a guide of sorts, however here are the steps:
1. Open **DNS Manager** on `server19`. 
1. Navigate to the **Forward Lookup Zones** for `alber.local`.
1. Right click and select **New Host (A or AAAA)**, then add in the information. 
1. Make sure creating the **associated PTR** record is also selected. **After** that you can finish and close the DNS Manager.

### Second Disk Configuration
Make sure that the machine has two disks, can check this using `fdisk -l`. We will use `/dev/sdb` to store our virtual machines that will be deployed from Fog.
1. Become **root** using `sudo -i`.
1. Run `fdisk /dev/sdb` to begin configuring out disk.
1. We will use fdisk to create a second partition within the disk. We will enter **n** for new partition, then **p**, then simply follow the defaults that are set.
1. Now we write the partition, do this by typing **w**. By running `fdisk -l` again we can see there is an empty partition. This is done with `mkfs.ext4 /dev/sdb1`, may take a moment. 
1. Lastly, we need to mount this to a directory as that is how Linux handles this. We muse modify a file called `/etc/fstab` to reflect this:

![image](https://user-images.githubusercontent.com/31737046/135475226-c29f183f-1fe0-4071-81f6-e39da413a14c.png)

1. Use `mount -a` to check that everything is done properly. We should have a `lost+found` file within our `/images` directory.

## Installing Fog
We will use the source version of Fog directly from GitHub. Can be found [here](https://github.com/FOGProject/fogproject).

1. Install `git` using `sudo yum install git`.
1. Then **clone** the **Fog** repository using `git clone https://github.com/FOGProject/fogproject.git`.
1. We should **turn off** SELinux as Fog does not get along with this service.
    1. Edit `/etc/selinux/config`, change `SELINUX=enforcing` to `SELINUX=permissive`.
![image](https://user-images.githubusercontent.com/31737046/135476693-b7c6093f-cdb9-47d6-a33f-f56e18b22eea.png)

1. In addition to this, **instead** of turning off the firewall, we will **create rules** to allow the services we need. 
1. To start out, we can run the `fogproject/bin/installfog.sh` and make the configuration look as follows. The installation may take some time. Once you hit this screen, open a **new root session on fog and follow the configuration**.

![image](https://user-images.githubusercontent.com/31737046/135477544-f9d2f828-0bb5-42fc-83df-82cf443bdb22.png)

**Before** navigating to the link seen in this image, we need to **allow services** through the firewall.
![image](https://user-images.githubusercontent.com/31737046/135478621-b83df8a0-b13d-4949-b0d5-aef039e283cf.png)

### Setting Firewall Rules
We need to add `ftp`, `https`, `mountd`, `mysql`, `nfs`, `proxy-dhcp`, `rpc-bind`, and `tftp` through the firewall.

This can be done by running this command while swaping out the service name:
`sudo firewall-cmd --zone=public --add-service=<service-name> --permanent`

Once all the services are entered, run `sudo firewall-cmd --reload`.
![image](https://user-images.githubusercontent.com/31737046/135480434-708b0a8f-8e6d-4e79-882f-5896c571e5b4.png)

### Permission Configuration
We also need to **change the permissions** using `chmod -R 775 /images` & `chown root:fogproject -R /images` so that they can be accessed by Fog.
![image](https://user-images.githubusercontent.com/31737046/135480927-210c8c73-57aa-42a6-b2d3-86c2dd8bb6cc.png)

Now that all of this is complete, we can proceed with the installation. Head to the **web portal** at `10.0.17.5` and follow those steps. Once you get to the login screen, head back to the terminal and proceed. This should have you set a username and password. Once the installation finishes, head back to the web portal and log in. Make sure all the graphs are **green** before proceeding.


