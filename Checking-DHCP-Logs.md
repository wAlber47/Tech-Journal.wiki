1. Log into DHCP01 through AD01.
1. `sudo cat /var/log/messages` will show you the logs. 
1. It is a good idea to use this command in combination with grep to search within the logs. 
    1. That would look like this, `sudo cat /var/log/messages | grep wks01-william`