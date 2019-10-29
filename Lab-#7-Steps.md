1. Disable root login on WEB01:
    1. Run `sudo nano /etc/ssh/sshd_config` and change the PermitRootLogin flag to no.
1. Create a named sudo user on WEB01:
    1. `useradd william`: creates user
    1. `passwd william`: sets a password for user
    1. `sudo usermod -aG wheel william`: adds user to sudo group
1. Use `nmtui` to change IP address to 10.0.5.4
1. Use either PuTTY or SSH to connect to WEB01 from AD, you have to add pointers to Server Manager
1. Once logged into WEB01 through remote connection, [follow these steps to install and work with Apache.](https://github.com/wAlber47/Tech-Journal/wiki/Apache-Installation)
1. [Use these steps to join this machine to domain.](https://github.com/wAlber47/Tech-Journal/wiki/Linux-Domain-Join)