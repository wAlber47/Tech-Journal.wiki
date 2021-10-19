**Page contains journal entries and troubleshooting steps for the labs and activities completed in this module.**

## Active Recon
Pippin is an unknown system on the Network. The only information known to us is the fully qualified domain name (FDQN) of the machine, which is `pippin.shire.local`. Using this information, I was able to find the IP Address using `nslookup pippin.shire.local 10.0.5.22`. Here, the 10.0.5.22 is the DNS server which we enumerated in a previous lab. 

![image](https://user-images.githubusercontent.com/31737046/137927157-52f8ef76-2cbc-40c5-ac3e-e1181c33b038.png)

Now that the machine's IP Address is known, we can begin scanning the machine with NMap. 

![image](https://user-images.githubusercontent.com/31737046/137927314-9558b698-19bd-4226-b801-9ede23348331.png)

From this scan, we learn that the machine has three open ports; 21 (FTP), 22 (SSH), 80 (HTTP). Utilizing this information, I began to test these ports using appropriate methods. The following screenshots display this:

#### Attempting to connect via SSH
![image](https://user-images.githubusercontent.com/31737046/137927831-c3e2b9a5-cfa6-47d9-95df-a86a7d479cae.png)

#### Connecting to the hosted HTTP Server at 10.0.5.25
![image](https://user-images.githubusercontent.com/31737046/137928131-cf32bdcb-ae2e-4f58-b588-5bf7e93ff81c.png)

#### Attempting to connect to the FTP Server at 10.0.5.25
![image](https://user-images.githubusercontent.com/31737046/137928320-562822b6-247f-485a-9aad-3d4efe42566d.png)

#### Once hearing that it is an anonymous FTP server, successful login with [default anonymous credentials](https://stackoverflow.com/questions/3936911/how-can-i-login-anonymously-with-ftp-usr-bin-ftp)
![image](https://user-images.githubusercontent.com/31737046/137928948-9e6b38f9-8acb-4039-b2aa-e2b35f8acd90.png)

## Remote Code Execution
Now that the reconnaissance is complete, we can begin to perform exploits on the machine. The FTP server is our primary focus for this as it is misconfigured.

Once we were able to gain access to the server and log in with anonymous access, we were able to upload files to the `uploads` directory. We tested this with a test file, and then furthered this by placing a backdoor on the system. This backdoor can be found at `/usr/share/webshells/php/simple-backdoor.php` and once placed in the uploads folder, allows for remote access to the machine.

Using this backdoor and a remote code execution attack, we were able to dump the access of the passwd file shown here:

![image](https://user-images.githubusercontent.com/31737046/137935483-03a8aa6f-f2c9-453f-b3f0-c5b58b967c50.png)

## Accessing Pippin
The user of interest here is `peregrin.took` and can be seen at the bottom of the list. From here, we will attempt to find other useful information using our backdoor as well as crack the password of `peregrin.took`.

We can also pull down the `LocalSettings.php` password in order to find a root password for the mediawiki database.

![image](https://user-images.githubusercontent.com/31737046/137938773-ed75c4d3-d3b9-4af2-914a-fcc213e23013.png)

Although this password is different from the normal root account, we can see if it works for other accounts that Pippin has. 

![image](https://user-images.githubusercontent.com/31737046/137939200-291f0b7a-b0a5-4650-9137-64747319b8d0.png)

Once in we were able to see the flag for the assignment. 

## Elevating to Root
In addition to this, we can access the database hosting the mediawiki application using `mysql -u root -p` and entering the correct credentials that we found. 

![image](https://user-images.githubusercontent.com/31737046/137940306-3c4bd7ab-d2e9-44ca-874f-18e14deae7cb.png)

Once logged in, it's useful to show the databases that are created. Although many of these are made by default, the `mediawiki_db` database is not. By running `use mediawiki_db;` and `show tables;`. This will list all of the tables that help mediawiki run. From this list, there were a few that seemed of importance. We can look into the tables by using `describe <table-name>;`. We looked into the user table.

![image](https://user-images.githubusercontent.com/31737046/137941141-02d5403f-cec9-44f8-90f4-e92bd272fb3c.png)

From here, the important information is most likely `user_name` and `user_password`. The command to retrieve this and the contents can be seen here:

![image](https://user-images.githubusercontent.com/31737046/137941570-7c649563-8cea-41ff-88a0-41186100ebfa.png)

At first, the syntax reminded me of a shadow file, but there are some differences. Using the [link](https://forum.hashkiller.io/index.php?threads/25-reward-need-help-in-formatting-modifying-mediawiki-pbkdf2-sha512-hashes.32787/) that was supplied in the assignment, and by editing the hash to look as follows as we have an older version:

![image](https://user-images.githubusercontent.com/31737046/137952828-7257e116-2fb7-4c53-8d1b-97c91fd379d4.png)

I was able to successfully crack the hash using hashcat which can be seen here:

![image](https://user-images.githubusercontent.com/31737046/137974733-989b6766-4729-4752-b43f-4633bc75c784.png)

This allowed me to log into the machine, elevate to root using `su` and get the root flag from the root's home directory.

Although I had this password, I wasn't able to log into the MediaWiki account. I got the hash again and re-ran the hashcat crack. This was the result the second time:

![image](https://user-images.githubusercontent.com/31737046/137977651-e9937003-78d3-4060-9d30-fe96ad5d4a96.png)

With this, I was able to access the MediaWiki Admin account. 