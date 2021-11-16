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
After seeing some keywords on the Bio page, I decided to use them to attempt to crack Gandalf's password. Although using RSMangler was the correct idea, the program couldn't produce this password. 

![image](https://user-images.githubusercontent.com/31737046/141792452-95247fba-d15a-4849-9c64-40c6045747c8.png)

Using this hint provided, I found that Gandalf's password was **gl@mdr1ng**. This can be used in the future when attempting to exploit the system.

### Exploiting phpMyAdmin
Upon seeing that the server was utilizing phpMyAdmin, I connected through the `10.0.5.32/phpmyadmin` link. Then logged in with the credentials found in the previous penetration testing steps. Directly below is the information for the phpMyAdmin service and the databases that I have access to:

![image](https://user-images.githubusercontent.com/31737046/141793937-08ae5393-6856-4a8a-9d69-683e5d78956f.png)

Now that the version of phpMyAdmin is known, we can go to [exploit-db](exploit-db.com) and look for vulnerabilities. I checked the `searchsploit` command as well, however nothing was there. On exploit-db, there are three vulnerabilities that we can attempt to leverage against Nan Curunir:

![image](https://user-images.githubusercontent.com/31737046/141794260-794a3545-16ca-46e3-9001-e3c0e3ee0cf2.png)

Utilizing the first of the three, [Exploit 50457](https://www.exploit-db.com/exploits/50457), we were able to perform a remote execution attack against Nan Curunir. Although it's just getting IP Addressing information, we can modify this to allow us to do other things:

![image](https://user-images.githubusercontent.com/31737046/141796338-cbf7d2f7-0bd2-4daf-8a7c-78e2124430b1.png)

Once I had this, my first attempt was to start up a reverse shell using:

![image](https://user-images.githubusercontent.com/31737046/141809309-4a57a109-383e-4a06-b4f5-61ec17f343a8.png)
![image](https://user-images.githubusercontent.com/31737046/141797919-3839594f-5e5f-43b7-803b-e06af8d6ac1b.png)

This didn't seem to want to work, so either my reverse shell script was wrong or something was going wrong in the background. My focus shifted to using the Linux permission errors that we're in the previous lab to attempt to find anything. I looked for both world writable files and SUID's as gandalf:

![image](https://user-images.githubusercontent.com/31737046/141810039-2aec80ef-c127-4ed3-860d-ff36177fe577.png)
![image](https://user-images.githubusercontent.com/31737046/141810095-7aaa35e6-8db2-47f6-80c1-35d41c42603e.png)

From the world writable scan, I found `user-flag.txt`:
![image](https://user-images.githubusercontent.com/31737046/141810205-dc1419b0-a806-4c8a-98a3-d788642e9aa5.png)

This made me figure if I found a way to elevate to root then I could do the same thing and find `root-flag.txt`

I was unable to find the “root-flag.txt” for this lab. I tried two different methods that I could think of, and neither of them seemed to work. Firstly, I tried to add an entry to the /etc/passwd file that would add a new root user with a hashed password that I created. Although this did in fact add an account, it didn’t allow me to log in with the remote entry, (very possible that I did something wrong as this seems like the correct method). The second method I tried was to start up a reverse shell using netcat. I could get the connection to go through, but couldn’t get into a shell in any way that I tried.