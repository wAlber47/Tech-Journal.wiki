1. Connect to DHCP01 from AD01. Disable 'IE Enhanced Security Configuration' in Server Manager.
1. Download [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).
1. Create a new putty connection for DHCP01-william on port 22.
1. Install yum using `sudo yum install dhcp`.
1. Edit the config file. 
1. Start DHCP Services.
1. After starting up DHCP, open up WKS01 and change the IPv4 properties back to automatic.
1. Then run `ipconfig /all` and you should have a new IP Address along with a DHCP server, and a lease time.
1. At this point, you can check the logs on AD01, or run a Wireshark capture along with `ipconfig /renew` to see the DHCP server dialogue with your system. 