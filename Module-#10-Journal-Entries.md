## Permissions Reminder
* Owner, Group, Everyone
* **4 = Read, 2 = Write, 1 = Execute**
* `chmod 777` should not be used.
* Keys commonly have 400 permissions.

## Permission Vulnerabilities
* To find all SUID programs, use:

`find <directory> -perm -u=s -type f 2>/dev/null`

* To find all world writable files/folders, use:

`find /usr -perm -o+w`

## Exploiting Nan Curunir
**This guide follows my steps that I used to exploit the machine. At the bottom of the page, there will also be a Penetration Test Report for this target.**

#### IP Address
* Enumerating the target's address using a previously found DNS server.

![image](https://user-images.githubusercontent.com/31737046/140963113-72fd2ee0-734e-4236-9674-44ed61191a85.png)

#### NMap Scan
* Utilizing NMap to find any open ports on the target.

![image](https://user-images.githubusercontent.com/31737046/140963245-58d27af9-a07f-4850-9ff6-e8d1a3e3bacd.png)

#### Open Ports
* Navigating to the HTTP Server displays a hosted page with a short description of Gandalf. I assume this site is open to some sort of vulnerability that can be exploited.

![image](https://user-images.githubusercontent.com/31737046/140963774-c6c08255-96f6-4d9e-a6ef-01fef2c384e0.png)

#### Password Cracking
After seeing some keywords on the Bio page, I decided to use them to attempt to crack Gandalf's password. Although using RSMangler was the correct idea, the program couldn't produce this password. Using a hint provided, I found that Gandalf's password was **gl@mdr1ng**. This can be used in the future when attempting to exploit the system.

