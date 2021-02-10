**Our tasks will include establishing a host on the WAN called rw01 (road warrior 1), configuring a firewall and adding two hosts to our DMZ network.**

## Configuring rw01
This machine is a Linux system based upon Ubuntu that will be used to test your firewall defenses. Find the Virtual machine's settings and ensure that your system is on the correct network.
1. Make sure that the Network Adapter is set to the WAN, then go in a change the hostname, create a sudo user, and switch the IP address to one set in IP addressing table. Test the connection by going to www.champlain.edu.

## Configuring fw01
vyOS is a fully functional but console based network appliance.  Today we are going to deal with it as a router, saving firewall functionality for another class.  Your job will be to join fw01’s three network interfaces to the appropriate networks and provide routing and NAT service to clients residing on those networks.
1. Make sure that the Networks Adapters are set as follows:
    1. #1  SEC350-WAN
    1. #2  SEC350-DMZ
    1. #3  SEC350-LAN
1. Boot up the machine and log in with the default credentials (vyos/Ch@mpl@1n!21).
1. Set the hostname, and then re-log.
#### Setting the Interfaces
1. The three adapters all have different addresses that are set in the IP Table, in order to set them, the command is `set interfaces ethernet <ethX> address <ip-address/subnet>'. You also have to make sure to commit, save, and delete the DHCP entry that may be there. 
1. You also need to set the Default Gateway with a static route.
    1. `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2` & `set system name-server 10.0.17.2`
1. Do not forget to commit and save.

## Configuring web01
1. As with the other devices, make sure to change the Network Adapter (DMZ), and set the IP addresses, hostname, and new user. You should be able to ping the firewall from here.
1. On fw01, you have to enable NAT and DNS forwarding:
```
configure
set nat source rule 10 description “NAT FROM DMZ to WAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```
1. Now you should be able to ping 8.8.8.8
1. On fw01, run these two commands:
     1. `set service dns forwarding listen-address 172.16.50.2` & `set service dns forwarding allow-from 172.16.50.0/29`
1. Now you should be able to ping google.com

## Configuring log01
1. Same as the others, (hostname, IP address on DMZ, and new user). 
1. Test ping to google.com before moving forward. If it fails something is wrong with either your network configuration or the DNS forwarding.
1. Install HTTPD. Then allow the ports through the firewall before starting and enabling the service.
1. Next step is to set a static route that tells the DMZ to route through the firewall's WAN interface.
1. In rw01, navigate to the Static Route menu, then enter 172.16.50.0, 255.255.255.248, and 10.0.17.133 respectively as the addresses. You can leave Metric empty. Restart the network and make sure that rw01 can access the Apache page at 172.16.50.3.
1. In order to continue with the next step, we need to allow port 514/tcp+udp through the firewall permanently.
On log01, the /etc/rsyslog.conf file needs to be modified to receive syslog messages over ports 514 tcp and udp. Uncomment the lines that under the comments "Provides UDP syslog" and "Provides TCP syslog".
1. Back on web01, create a file under `/etc/rsyslog.d/sec350.conf`, make it contain "user.notice @172.16.50.5" and restart the rsyslog service.
1. Still on web01, test the logging service by running `logger -t test TESTFROMWEB01TOLOG01`
1. Moving back to log01, run `sudo tail /var/log/messages` and you should see the test we just sent from web01.

###### https://docs.google.com/document/d/1VJ7SgFPU12oi9BmF1piw0xRr-AOlzVw6h2cE20kkX5o/edit#
