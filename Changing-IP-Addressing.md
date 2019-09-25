1. Check to see if an IP address has been assigned, using `ifconfig`.
1. Use the `nmtui` command, then change these settings:
    1. IPv4 from Automatic to Manual.
    1. IP Address and Subnet Mask: 10.0.5.3/24
    1. Gateway: 10.0.5.2
    1. DNS: 10.0.5.5
    1. williamalber.local (or william.local)
    1. Hostname: dhcp01-williamalber
1. Make sure to apply your changes before you leave the GUI.
1. Use the command, `systemctl restart network`.
