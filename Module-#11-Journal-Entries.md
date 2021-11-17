## Metasploit Basics
The Metasploit Project is a computer security project that provides information about security vulnerabilities and aids in penetration testing. It's used extremely commonly to exploit vulnerable systems. As we saw in the lab, utilizing Metasploit can drastically decrease the time it takes to exploit a vulnerable system.

#### Basic Commands
* `sudo msfconsole` - launches the metasploit console
* `use exploit <path-to-exploit>` - specifies an exploit to use
* `options` - displays the options for a specified exploit

![image](https://user-images.githubusercontent.com/31737046/142016747-4d1dfc08-d37c-42bb-99b2-0ebd1a88ee92.png)

* `set <param-name> <param-option>` - sets the option for a parameter

![image](https://user-images.githubusercontent.com/31737046/142017244-9822e793-8898-42c0-b1e9-33ac66263720.png)

* `show payloads` - displays the various payloads that can be used
* `exploit` - runs the exploit after configuring all the options
* `sysinfo` - **post exploit**, shows system info
* `shell` - **post exploit**, starts a dumb shell on the system
* `python -c 'import pty;pty.spawn("/bin/bash")'` - **post exploit**, upgrades a dumb shell to a smart shell

## Exploiting Nan Curunir with Metasploit
Just like last week's lab, we are going after Nan Curunir. However this time we are using Metasploit, which made it much easier. Below, I will go through the steps I took with Metasploit to gain a foothold and elevate to root on the machine. 

#### Finding a Vulnerability
We knew from exploiting Nan Curunir for the first time, that it was vulnerable to [CVE 2018-12613](https://www.exploit-db.com/exploits/50457). With this knowledge, I began looking online to see what I needed to do within Metasploit to exploit this. 



On my own, it took me close to three hours to gain access and elevate to root on Nan Curunir. By utilizing Metasploit, I was able to gain a foothold and elevate to root within 15 minutes.

#### [Short Video Documenting my Interactions with Nan Curunir](