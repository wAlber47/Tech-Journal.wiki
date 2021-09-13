**Page contains journal entries and troubleshooting steps for the labs and activities completed in this module.**
## Host Discovery Activity
For this activity, we were using various techniques to enumerate hosts within our target network. In the beginning, we manually created one liners to ping IP's in a range. At the end of the activity, we used NMAP to accomplish this same task.

### Using One Liners
The first task was to create a one liner that would ping sweep a range of addresses. This is the method that was found to accomplish this:

`for i in $(seq 2 50); do ping 10.0.5.$i -c1 & done | grep -o "from 10.0.5.*" | grep -Eo '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' > sweep.txt`

I'm fairly certain that there is a much simpler way to do this, possibly eliminating one of the `grep` statements. However, in my efforts to accomplish this I was unable to produce a result that was only the IP Address. The other commands produced similar results, but they all contained other text that wasn't necessary in the results. 

We also used `fping` to sweep a range of addresses, this was a much more simple command:

`fping -g -a -q 10.0.5.0/24 > sweep.txt`

![image](https://user-images.githubusercontent.com/31737046/132372821-80b6b505-1711-497d-b09c-d1628697f8f1.png)

Both of these could also be run without the `>` or with a `tee` statement in order to produce live results. 

### Using NMAP
This is an extremely large tool that can be used for lots of things, so starting out we focused on the `-sn` switch within the command. This tells the command not to a port scan after host discovery, and to only produce a list of available hosts that responded to it's probes. Often also known as a ping scan.

With the NMAP scans, the syntax for the one liners could be much simpler. For example, I was able to figure out how to use this ping sweep to only use one `grep` command. This can be seen here:

![image](https://user-images.githubusercontent.com/31737046/132373613-eba25dd3-6349-41ea-8d40-1a53e1bac043.png)

With could modify this to do more than just host discovery in the future, simply by switching out the options that are ran with the command. 

## Port Scanning #1
Looking more into ping sweeping methods, similar to the Host Discovery activity, more focused on Bash and NMAP than the Host Discovery activity. In this journal, I'm not going to cover the basic stuff as that was straightforward and understood easily for me. 

For the main part of this lab, we were modifying and running a bash script against a specific set of files. These two files, `hosttargets.txt` and `porttargets.txt`, were referenced in the main script, [portscanner.sh](https://github.com/wAlber47/Tech-Journal/blob/master/sec335/mod2/portscanner.sh). My version of this script was modified slightly from the original to take user input for the location of these files. This just makes it easier to use in the future as instead of editing the script I can just input different files after running. 

As for the other steps in this lab, they were all easily understood, and they can be found [here](https://docs.google.com/document/d/1Q7Cf-h3pGgNaEqsj0qLblp6_Mtz6M9YT0ht2O6Oiiz8/edit#heading=h.fh8dcs1sbt6n) for any further information.

## Port Scanning #2
In order to run an NMAP Scan against any port, you simply run `sudo nmap <ip-address> -p <port>`.

To turn on "High Performance Mode" on a Windows 10 Machine, simply run `powercfg -list`, then `powercfg /setactive <GUID>`.

#### Syntax
- Always run scans as sudo.
- use `nmap [target]` to perform a basic scan on a single target.

#### Flags
- `-sV` = perform version detection of the services running on the open port
- `-A` = called 'Aggressive Detection Mode' and it runs several operations at once (which are additional flags).
- `-p` = used to specify ports to run the scan against, can do a range or lists.
- `-O` = Operating system detection
- `T0` through `T5` specifies the level of aggression the scan will be performed with.

I've also found this cheat sheet and the NMAP documentation that seem to be very useful:
##### [nmap Cheat Sheet](https://cs.lewisu.edu/~klumpra/camssem2015/nmapcheatsheet1.pdf)
##### [Documentation](https://nmap.org/book/port-scanning-options.html)