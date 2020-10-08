This assessment will consist of a hands on portion, in which you will build one Certificate Authority and one Web Server from scratch. These will be configured to provide HTTPS. On this page, is a combination of all the labs in which we have done building up to this assessment. Following this guide in order should lead to success on the assessment.

## [Creating Simple Web Server](https://champlain.instructure.com/courses/1413996/assignments/17010972?module_item_id=61314667)
In order to provide HTTPS on a server, we must first install and configure our own Apache server.
1. Download the VM's ISO file, change the Network Adapter to Bridged, and walk through the installation process. Make sure to turn on the "Network & Host Name" section of the CentOS installation summary. You will also have the option to make a new user account, make sure that this user is an Administrator. Restart the VM and log in as your new user.
1. Run `dhclient` and then `ip addr` to see if you have an IP address. Keep track of it for later.
1. Install Apache and HTTPD with `sudo yum install -y httpd`.
1. We will also need to modify the firewall to allow Port #80/TCP. Remember to reload and make it permanent.
1. Once we have opened the firewall, we can start httpd with `sudo systemctl start httpd`. Check the status and make sure it is running.
1. To test the server is up and running, `curl http://<ip-address> | grep "working properly"` or navigate to the page in your browser. 

## [Basic HTML Page](https://champlain.instructure.com/courses/1413996/assignments/17010964?module_item_id=61314669)
In case our web page needs to feature something basic, I've included this lab and it's basic information.
1. For any Apache server, `/var/www/html` is the default root directory. Change to `root` and navigate there.
1. In order to edit the page, use basic HTML to create a simple title and body.  
1. Once you've made changes, restart the service and check the web page through your browser. 
1. In case the page needs relative or absolute links inside them, here is that [lab](https://champlain.instructure.com/courses/1413996/assignments/17010998?module_item_id=61314683).

## [HTTPD Change Port](https://champlain.instructure.com/courses/1413996/assignments/17011004?module_item_id=61314685)
Similar to above, this may not be included in the lab, but having it included is better than not having it. 
1. All you have to do is `vi /etc/httpd/conf/httpd.conf` and edit the line that says "Listen 80" to say "Listen <port-number>".

## [Certificate Authority Lab Prep](https://champlain.instructure.com/courses/1413996/assignments/17010966?module_item_id=61314743)
This is the start of the Certificate Authority Process. All that happens here is creating the CA's VM and some very simplistic configuration.
1. Download the ISO, swap to Bridged Networking, and follow the installation process. We will need a named user, so make sure to create that. AS well as changing the Network setting. 
1. Once logged in as your new user, allow Port #22/TCP through the firewall. 
1. Make sure SSHD is running on the system as we will need it later. 

## [Certificate Authority Lab](https://champlain.instructure.com/courses/1413996/assignments/17010968?module_item_id=61314745)
In this part we will use OpenSSL to request and sign certificates. 
1. As sudo, move to `/etc/pki/CA` and run `touch index.txt`, as well as `echo 1000 > serial`.
1. In order to create our CA's private key we need to run `openssl genrsa -des3 -out private/cakey.pem 2048`.
1. To create the CA's certificate, run `openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem`.
   1. Make sure that Skiff101 is your Organization name, unit name, and common name. 
   1. All the information must be the same later on, so make sure there are no typos.
1. Back on the Web Server, we need to create a certificate request there. Run `openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr`. Make sure to do this from a directory you can find easily. 
   1. Make sure the entries match, and leave the 'extra' attributes blank. 
1. Use SCP to transfer websrv.csr to the Certificate Authority. `scp websrv.csr root@<ip-address>:/etc/pki/CA`
1. On the Certificate Authority, we will sign the Certificate using `openssl ca -out websrv.crt -infiles websrv.csr`. After this, confirm that the .crt has information using `ls -l` and `cat`. If there is an error, run `echo 1 > serial` and try again. 
1. `scp websrv.crt walber@<ip-address>:/home/walber` will send the file back to the Apache web server.
1. You will need to move the files to `/etc/pki/tls/certs` in order to proceed. `sudo cp websrv.crt websrv.key /etc/pki/tls/certs`

## [Configuring Apache for HTTPS](https://champlain.instructure.com/courses/1413996/assignments/17010974?module_item_id=61314759)
You will use the certificate file your group created to set up HTTPS on your web server.
1. Check that "websrv.crt" and "websrv.key" both contain information.
1. Install mod-ssl with `yum -y install mod_ssl`.
1. Edit `/etc/httpd/conf.d/ssl.conf`, find SSLCertificateFile and SSLCertificateKeyFile and change both of them to match the path and file names on your server.
    1. `SSLCertificateFile /etc/pki/tls/certs/websrv.crt`
    1. `SSLCertificateKeyFile /etc/pki/tls/certs/websrv.key`
1. Add Port #443 to the Firewall and reload. 
1. `sudo vi /etc/httpd/conf/httpd.conf` and edit "ServerName" to say `ServerName <ip-address>`.
1. `sudo systemctl restart httpd`
1. Navigate to your server using HTTPS and you should have success! 
