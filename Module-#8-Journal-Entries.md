**Page contains journal entries and troubleshooting steps for the labs and activities completed in this module.**

## Weevely
Webshells like `simple-backdoor.php` are effective but are not terribly stealthy.  Basic IDS/IPS systems will be able to detect "shell-like" behavior by seeing content that looks like commands, prompts and sensitive files like /etc/passwd. Kali has a built in tool that can help us get past this. Weevely is a stealth PHP web shell that simulate telnet-like connection. It is an essential tool for web application post exploitation, and can be used as stealth backdoor or as a web shell to manage legit web accounts, even free hosted ones.

We will use this tool in order to start a new backdoor session on Pippin. Creating the backdoor can be done with `weevely generate <password> <path>`, as seen here:

![image](https://user-images.githubusercontent.com/31737046/138900775-985166f9-5318-40ff-b8b1-3bc149e633e3.png)

This creates a PHP file that we can then place on a machine in order to execute our attack, after placing this on Pippin's FTP server we can run `weevely <ip-address+path> <password>` in order to get into the machine:

![image](https://user-images.githubusercontent.com/31737046/138901078-80302b01-c362-4763-87c6-f2a48fc0825d.png) 

The advantage that we saw from the other `simple-backdoor.php` is that the traffic on Weevely is being encrypted so that normal IDS/IPS cannot detect it as easily as a basic backdoor.