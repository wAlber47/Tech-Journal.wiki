1. On the first log-on to this machine, you will be prompted to setup a username and password. Be sure to remember it.
1. Set the Network Adapter settings:
    1. Use `sconfig` to change things like IP Address, Subnet Mask, Default Gateway, DNS Server, and the Server Name.
1. Use the Domain/Workgroup option in `sconfig` to join your local domain.
1. You can then use your domain account to log-in after a reboot.
1. After FS01 is on the domain, head to AD and install File Service Tools and File Server Resource Manager Tools. You must be the domain admin to do this.
    1. These will be under Features, not Server Roles.
1. Once both of those have installed, Add a Server to Server Manager.
1. Create the OU Structure Specified [Here](https://github.com/wAlber47/Tech-Journal/wiki/OU-Structure)
1. Make sure that File Service Resource Manager Role is installed onto FS01. 
1. Run the following command to open the firewall for File server:
    1. From FS01: `netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`
1. On AD, go to File and Storage Services and right click on FS01. You should be able to see File Server Resource Manager. If you cannot you have done something wrong.
1. From this option, you are able to create rules for certain file services and file locations.