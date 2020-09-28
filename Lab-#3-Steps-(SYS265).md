## Initial Settings
* Set your CentOS VM's network setting to the LAN. 
* First you have to create a new named user and add it to the admins group.
* Then, disable SSH remote logins by going to the `/etc/ssh/sshd_config` file with a text editor and editing the following line: `#PermitRootLogin yes` to say `PermitRootLogin no`.
## Changing IP with NMCLI
In this lab the IP Address we used was 10.0.5.234/24.
* `nmcli con edit ens192` - choosing the connection to edit
* `print ipv4.address` - should show the current IP address or null
    * If it has a current IP Address run `remove ipv4.address <ip-address>/24`
* `set ipv4.address <ip-address>/24` - to set new IP address
* `verify` - makes sure the address is valid
* `save` + `quit`
* `systemctl restart NetworkManager
## Setting up Cockpit Service
Cockpit is the new web GUI that can be used with CentOS 8 servers.
* Should be pre-installed in CentOS servers.
* To enable: `sudo systemctl enable --now cockpit.socket`
* Then allow through the firewall with:
``` 
sudo firewall-cmd --add-service=cockpit --permanent
sudo firewall-cmd --reload
```
* Should then be accessible at https://<ip-address>:9090/
## Adding Dashboards to Cockpit
The cockpit-dashboard package provides the "Dashboard" tab in the interface. This package is optional, but is to be installed in this lab.
* On your CentOS server, run `sudo yum install cockpit cockpit-dashboard` to install the dashboard tab.
* Make sure to install and allow cockpit through the firewall on the servers you wish to monitor.
## Adding to Domain
* Tools to Install: `sudo dnf install realmd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation authselect-compat`
* Check that the domain is discoverable by running: `realm discover <domain-name>`
* Assuming last step was successful, run `sudo realm join <domain-name> -U <domain-admin-username>` and follow the prompts. You can test your connection to the domain by running `realm list`.
## Making Domain Admins Part of Sudoers
* **Use visudo** to edit `/etc/sudoers`
* Add: `%domain^admins ALL=(ALL:ALL) ALL`