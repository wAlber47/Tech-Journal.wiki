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

### Setting DHCP Options
On our **domain controller**, we need to configure DHCP options so that we can PXE boot onto machines. This can be done by going to **Scope Options** -> **Configure Options...**, and then setting them as follows:

![image](https://user-images.githubusercontent.com/31737046/136194815-f149e216-5a95-4bb4-8fd7-319573968718.png)

## Fog Capture and Deploy
### Extracting Base Image
For this piece, we will be extracting the snapshots that we created when initially setting up our virtual machines, specifically for `xubuntu-wan`. 

1. To start, open **CMD** and invoke powershell with `pwsh`.
2. Create a **connection** to our vCenter instance with `$vserver = "vcenter.alber.local"` and `Connect-VIServer($vserver)`.
3. Initialize our `$vm` variable with `$vm = Get-VM -Name xubuntu-wan`.
4. Next, we will carve out the snapshot with `$snapshot = Get-Snapshot -VM $vm -Name "Base".
5. To use this, we are going to **create another linked clone**. But before we do that, we need to create some **base variables** to be used in the process:
    1. `$vhost = Get-VMHost -Name "super4.cyber.local"`
    1. `$ds = Get-Datastore -Name "datastore2-super4"`
    1. `linkedname = "{0}.linked" -f $vm.name`
6. To **create** the linked clone, run `$linkedvm = New-VM -LinkedClone -Name $linkedname -VM $vm -ReferenceSnapshot $snapshot -VMHost $vhost -Datastore $ds`.
7. Now that we've gotten the base in a linked clone, we want to separate this link to create a standalone VM. Use `$newvm = New-VM -name "uxubuntu-20.04-base" -VM $linkedvm -VMHost $vhost -Datastore $ds`, this should run and then create the new VM. 
8. Then give the VM a snapshot with `$newvm | New-Snapshot -Name "Base"`, as it will come with none.
9. Finally, we **remove** the **linked VM** as that was just a temporary step to create the base virtual machine. Use `$linkedvm | Remove-VM`.

### Setting Capture Target
The steps for creating the capture target we want, are almost exactly similar to [here](https://github.com/wAlber47/Tech-Journal/wiki/Milestone-%234:-vCenter-AD-Integration,-PowerCLI-and-Linked-Clones#creating-linked-clones). When we created a linked clone for the Fog virtual machine, the only switch is the `$base_vm` should point to the `xubuntu-20.04-base`. Also, the name should be `xubuntu-capture-target`.

### Capturing Image
Before we start capturing the image and sending it to Fog, we want to prepare Fog for this process. To start, log into Fog at `https://fog/fog`. Navigate to "Images", then "Create New Image". Configure the settings as follows, everything else can be left to default:

![image](https://user-images.githubusercontent.com/31737046/136199433-d88d5fb8-1712-4ae3-803f-592b43c1c49d.png)

We can add it, then view all the images to see it was created.

Then, set the Virtual Machine to force boot during the next power on. We can now boot up the machine that we created and begin sending the image to Fog.

Once it boots to the Bios, navigate to **Boot** and change the **Network** to boot first. It should load into Fog now. We are going to do a **Quick Registration**. It's going to begin, and we are going to shut down the virtual machine. 

If we navigate back to Fog, then hosts, then List All Hosts, we should now see a **New Host** that has been created for our `xubuntu-20.04-base` machine. Select the capture task, and under the Operating System drop-down, click on the correct option. 

Once that is complete, we can go to **Tasks** -> **List All Hosts** -> **Capture**, this should add an active task to the menu.

Now head back to **vCenter**, make sure the boot options are set, and then power on the Virtual Machine again. Once you boot from the Network, you should enter the image capture session, this will look very similar to this:

![image](https://user-images.githubusercontent.com/31737046/136201578-f5339731-5dab-45ea-b533-987bb50d7921.png)

This will run for a while, then we should be able to see our virtual machine within Fog. Once this is done, we can remove the `xubuntu-capture-target` virtual machine. 

### Deploying Image
Now that the image is uploaded to our Fog server, we can pull it down when we want to create new Virtual Machines. 

In order to test this, we are going to create a new VM titled `xubuntu-deploy`. Place this on **Datastore2**, set **ESXi to 6.5**, OS to **Ubuntu Linux (64-bit)**, **2GB RAM**, hard drive **31GB**, place on **480-WAN**, and make sure to **thin provision** the hard drive.

Just like we did with the capture, we want to force Bios setup and boot to the Network. You may get booted out quickly so when you get to the Fog menu, navigate to **Deploy Image**, then log in with fog credentials. 

Our capture image should pop up, and that should be selected. Deploying this image may take some time and will look something like this after a minute or so:

![image](https://user-images.githubusercontent.com/31737046/136203488-a86cdd86-0aaf-4d52-bdc0-f390cd81b8a3.png)

Once the process finishes, we can select **Boot from Hard Disk**, and `xubuntu` should boot up. 

## Another OS Creation
**This piece of the Wiki will hold the screenshots and deliverables for going through the base vm creation, fog capture and deploy process.**

**The Operating System that I will be using is Windows 10.**

✅ Created Windows 10 Base VM

✅ Sys-Prepped the Machine

✅ Captured by Fog

![image](https://user-images.githubusercontent.com/31737046/136203488-a86cdd86-0aaf-4d52-bdc0-f390cd81b8a3.png)

![image](https://user-images.githubusercontent.com/31737046/136210889-7b4ef80d-0a44-45d6-a0cf-dc0987e4a7ba.png)

✅ Deployed Workstation VM (wks1) to Domain using Windows 10 Fog Capture

![image](https://user-images.githubusercontent.com/31737046/136211678-9d9b02b3-293d-412a-b26f-874a7be96fb9.png)

✅ Booted wks1 to Windows 10 Successfully

![image](https://user-images.githubusercontent.com/31737046/136212665-5efb1cc8-32b6-4823-953d-a1e10579189b.png)
