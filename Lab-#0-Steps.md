## FW01 Setup
1. Log into fw01 after switching the network adapters, (1-WAN, 2-LAN).
1. Settings to follow are:
    1. em0: WAN, em1: LAN
    1. WAN IP: 10.0.17.113
    1. LAN IP: 10.0.17.2
    1. WAN Gateway: 10.0.17.2
    1. No to other settings
1. Test connection by pinging google.com
## WKS01 Setup
1. Log into wks01 after switching the network adapters, (1-LAN).
2. Network settings:
    1. IP: 10.0.5.100
    1. Gateway + DNS: 10.0.5.2
    1. Hostname: wks01-walber
1. If fw01 setup has been completed, then log into 10.0.5.2 using admin/pfsense:
    1. Hostname: fw01-walber
    1. Domain: walber.local
    1. DNS: 8.8.8.8
    1. Uncheck RFC1918 Networks
1. Test connection to 10.0.5.2, (gateway), and google.com
## AD01 Setup
1. Log into ad01 after switching the network adapters, (1-LAN).
1. Using `sconfig` configure the following:
    1. IP: 10.0.5.5
    1. Gateway: 10.0.5.2
    1. DNS: 10.0.5.2
    1. Hostname: ad01-walber
1. System should restart.
1. Install Active Directory using Powershell:
    1. `Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
    1. `Install-ADDSForest -DomainName walber.local`
### Join WKS01 to Domain
## Configure MGMT01
1. Log into mgmt01 after switching the network adapters, (1-LAN).
1. Using `sconfig` configure the following:
    1. IP: 10.0.5.10
    1. Gateway: 10.0.5.2
    1. DNS: 10.0.5.5
    1. Hostname: mgmt01-walber
1. Join PC to domain, (walber.local).
1. When restarting, make sure to log into the domain and not the local host, (domain\user).
1. Install "ADDS and AD LDS Tools", "DHCP Server Tools", "DNS Server Tools", and "File Services Tools" under "Remote Server Administration".
1. Then add ad01 to the list of managed servers.
1. Create two new named users:
    1. first.lastname
    1. first.lastname-adm (domain admin)
1. Add a [Reverse Lookup](https://github.com/wAlber47/Tech-Journal/wiki/Adding-a-DNS-Record) zone for 10.0.5. network
1. Create an A and PTR record for fw01-yourname
1. Add the PTR records for ad01 and mgmt01. You should then have 5 total Reverse Lookup Zones. 
1. Log out and check that your admin login works properly. 
