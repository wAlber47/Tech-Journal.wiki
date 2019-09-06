1. Open your vSphere page, https://vcenter01.cyber.local or use https://viewportal.champlain.edu for remote access.
1. Ensure that your Windows 10 workstation can ping champlain.edu. 
1. Edit the network adapter settings so that ad01's Network Adapter is SYS255-B-LAN-yourname.
1. Start up the VM, skip the product key, and set a strong Administration password that you will remember.
1. Launch Server Manager.
1. Make sure you have settings that match [these](https://github.com/wAlber47/Tech-Journal/wiki/Server-Manager-Settings).
1. Reboot and once restarted, run commands to ensure name changed and that you are connected to the internet.
1. Download ADDS role.
1. Promote the server. After doing this we will receive a DNS error.
1. On your next login, you will be logging in as the Domain Admin instead of the Local Admin. 
1. Next, you will add a DNS Record.
1. All that's left to do after that to do is to add the Windows 10 workstation to the domain.