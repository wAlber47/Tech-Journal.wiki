1. Use yum to install the httpd package: `sudo yum install httpd`
1. Add firewall rules to add HTTP and HTTPS services to the firewall.
    1. Add HTTP: `firewall-cmd --add-service=http --permanent`
    1. Add HTTPS: `firewall-cmd --add-service=https --permanent`
    1. Reload: `firewall-cmd --reload`
    1. To Check: `firewall-cmd --list-all`
1. After those commands run without failure, use `systemctl enable httpd` and `systemctl start httpd`


* You can make files at `/var/www/html/` that change what is displayed on the web-page, name them "index.html"
