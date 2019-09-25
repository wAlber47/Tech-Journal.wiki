* In order to Secure SSH, you must make a small change to a file in Linux.
    * Navigate to `/etc/ssh`, then run `nano sshd_config`.
    * From here, you will be in a text editor, look for the option 'Permit Root Login'. Once you find it set it to 'no'.
    * Once you save the file, run `sudo service sshd restart`. Try to log into root from ssh.

* [This link was fairly helpful](https://askubuntu.com/questions/27559/how-do-i-disable-remote-ssh-login-as-root-from-a-server)