1. Make sure config file has the correct configuration before proceeding. All of these commands must be run by sudo.
1. Use the command `systemctl restart` to restart the system.
1. `systemctl start dhcp` will begin the DHCP service.
1. `systemctl status dhcp` will check the status of DCHP.
1. `systemctl enable dhcpd` will enable the service to start at boot.
1. Use `firewall-cmd --list-all` will show off everything allowed through the firewall.
1. Use `firewall-cmd --add-service=dhcp --permanent`, `firewall-cmd --reload`, and `firewall-cmd --list-all` again to allow DHCP through the firewall.
1. If a new DHCP option appears in services, then you've done this correctly.