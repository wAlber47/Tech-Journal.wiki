## Disable DHCP Failover
1. On Server Manager, open up the DHCP Management Window. 
1. From there navigate to Actions -> DHCP Failover. Follow the steps to stop the relationship.
1. Then set AD01 as your main DHCP Server.
## Removing DNS Records
1. Open up DNS Manager.
1. Remove the A-Records for the servers that are being deleted. 
1. Make sure the other types of records also got deleted.
## Remove Machines from Domain
1. Open Active Directory Users and Computers.
1. Disable the computers that are going to be removed, and then delete them.
1. This will remove them from the domain.