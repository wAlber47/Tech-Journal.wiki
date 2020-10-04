## Initial Setup
* Configure VMWare networking so that the Docker machine is on the local network, with an IP Address of 10.0.5.12. In order to configure IP address here, you need to use Netplan. Here's a [link](https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux) to help.
* Hostname should be set to "docker01-walber". In order to do this, follow this [guide](https://linuxize.com/post/how-to-change-hostname-on-ubuntu-18-04/).
* Create a new user that has admin access and can be remotely accessed through SSH.
* Add proper DNS records for the server.

## Installing Docker
* Follow Steps #1, #2, and #3 on this [guide](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04).
* To confirm that a sudo user can access docker, run `docker version`. You should see output with related information.

## Setting Up WordPress
* Use this guide to help you get started on the installation, you may have to work with the [firewall](https://linuxconfig.org/how-to-open-allow-incoming-firewall-port-on-ubuntu-18-04-bionic-beaver-linux) in order to allow traffic through on specific ports. Specifically port 32768/TCP.
* From here, you should be able to follow the installation online to log in and create web posts. 