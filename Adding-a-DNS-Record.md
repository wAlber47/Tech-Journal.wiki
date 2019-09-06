Find and invoke the DNS Manager from the Server Manager/DNS/AD01 menu.

### Forward Lookup Zone:
1. Expand the Forward Lookup zones and find your new domain.
1. Entry should be under ad01.williamalber. This allows you to ping ad01 by hostname or domain name. 
1. Right click on william.local and add a "New Host (A or AAAA)."
    1. Name: fw01-william
    1. IP Address: 10.0.5.2
    1. Check "Create associated pointer (PTR) record)."
1. You should get an error that the PTR record cannot be created. This is because the lookup zone cannot be found. 
1. To fix this we need to create a reverse lookup zone.

### Reverse Lookup Zone: 
1. Right click on the reverse lookup zone in DNS manager.
1. Add a new zone.
    1. Network ID: 10.0.5.-
1. This next step can be tricky:
    1. To create a PTR record from the A record of fw01 and ad01 you must uncheck, apply, and update the PTR record check box and re-apply fw01's properties. 
    1. In order to see changes you may have to changes, you may have to refresh. But you should end up with a 10.0.5.2 and 10.0.5.5. reverse lookup zone.
