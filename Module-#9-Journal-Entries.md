**Page contains journal entries and troubleshooting steps for the labs and activities completed in this module.**

## SQLi Review

## Exploiting Gloin
Our task for this lab is to exploit a new machine, named **Gloin**. Going in, we know nothing about the machine besides it's name. First thing to do in this case, is to enumerate the **IP Address** for the machine using a previously discovered DNS server.

![image](https://user-images.githubusercontent.com/31737046/139872250-b6705121-8644-496f-ac5f-ed55b5cd06a9.png)

Now that we have this address, we can run **NMap scans** on the machine to discover any services that the machine is running.

![image](https://user-images.githubusercontent.com/31737046/139872392-b642bbbe-fdfe-4eec-b10e-1825b5eb7f25.png)

Here we see that there are three services running on Gloin, (SSH, HTTP, and MS-WBT-SERVER). Upon investigating these services, I discovered these findings:

* **SSH (OpenSSH for Windows_7.7)**: Typical SSH login session, will investigate further down the line once more information is discovered.
* **HTTP (Apache HTTPD 2.4.51)**: Navigating to `https://10.0.5.31:80` loaded nothing.
* **MS-WBT-Server**: Used for Windows Remote Desktop and Remote Assistance connections, upon further investigation it seems like there are vulnerabilities relating to this service. Especially due to the fact that the SSH service is running on Windows 7.7, which is extremely outdated.

At this point, I had only tried connecting to the HTTP server on Port 80, (not realizing it was running on port 443), which led me down a rabbit hole.   I transferred all the random stuff I did to the end of the documentation. But here, I document my attempts at performing a SQL injection attack on Gloin. 

* **HTTP (Apache HTTPD 2.4.51)**: Navigating to `https://10.0.5.31:443/` loaded into a page asking for a reference exam.

**Vulnerability: SQLi**

I established the various URL's on Gloin to be: 
* `10.0.5.31/entrance_exam/login.php`
* `10.0.5.31/entrance_exam/admin/login.php`

Once seeing both of these, I decided to focus my attack on the Admin version of the login page. 

By inputting `admin' or '1' = 1'` with any password in the login screen I was able to login to the course page as the Administrator. This page gave me some more information, but wasn't aware of anything of too much importance that came from here.

**I ran a few SQL Injection attacks that allowed me to pull these results from the page:**
***
![image](https://user-images.githubusercontent.com/31737046/140773376-2de4c891-ed95-4ee9-afba-0a4134e7167a.png)

This allowed me to Access the Online Entrance Exam System with Gloin's account, I was also able to access John D Smith's account. Couldn't find anything of value from this page.
***
Using a SQL injection found online, we were able to get the hash of the administrator password.

![image](https://user-images.githubusercontent.com/31737046/140776590-af28504a-b95d-42b8-aec0-fc0bb37eea3e.png)

When entering that into an online hash cracking site, we found the admin's password:

![image](https://user-images.githubusercontent.com/31737046/140776746-6ae9c726-c6f9-45bb-8d3c-de9faa2d6a2b.png)
***

### User Flag
![image](https://user-images.githubusercontent.com/31737046/140777440-2903223b-e121-4cd0-9a8f-b977b6633e97.png)

### Root Flag
![image](https://user-images.githubusercontent.com/31737046/140777094-aaf38609-0ee7-484f-ba9b-4c73eac6c807.png)


### Other Attempts
From this point, the goal was to find a vulnerability that could be leveraged against the machine. To do this I first attempted to use `nmap -v --script vuln 10.0.5.31`. This proved to not be useful, as the scan gave me no additional information about any vulnerabilities. However, while waiting for the scan to run, [this OpenSSH 7.7 vulnerability](https://medium.com/@lcolin250/openssh-7-7-vulnerability-b6886e82f6f6) was found. CVE-2018–15473 is a way to enumerate users on a system without having any acccess. With all this said, I installed the [exploit script](https://github.com/epi052/cve-2018-15473)

![image](https://user-images.githubusercontent.com/31737046/139876270-05d784d9-03d7-4ec9-a073-28868c8f111e.png)

Quickly I ran into issues with this, but figured it was the script and not the vulnerability. Remembering about `searchsploit`, I looked for OpenSSH 7.7 vulnerabilities this way. Most of of the ones that I found kept giving me an error with **paramiko**, and nothing I did was able to correct it.

### Mitigations
As an administrator for Gloin, you would want to serialize the input as much as possible to prevent any SQL injections. Also maybe scrubbing some of the data that appears in the error messages could help deter attackers from gaining information.

##### [Reflection](https://github.com/wAlber47/Tech-Journal/wiki/Reflections)