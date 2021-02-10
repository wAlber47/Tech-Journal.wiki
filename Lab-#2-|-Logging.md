**In this lab we are going to configure our log01 server to store its logs in an organized manner.  We are also going to configure web01 and fw01 to send logs associated with authentication and authorization to log01.  We will then install and configure Splunk to consume, index and display this data.**


## Log Organization
Having all of our remote logs stuffed into log01's  /var/log/messages or /var/log/secure is not helpful. Remote logs should be segregated and ideally stored on reliable and redundant storage in a manner that supports dealing with discrete event types. We are going to store logs in a directory hierarchy in order to provide this organization.
1. On log01, change the following lines in `/etc/rsyslog.conf`
     1. Comment out `$ModLoad imudp`, `$UDPServerRun 514`, `$ModLoad imtcp`, and `$InputTCPServerRun 514`
1. Now download a new logging file to `/etc/rsyslog.d/03-sec350.conf` from **10.0.17.3**, (the internal jump box). This can be done with `wget http://10.0.17.3/sec350/03-sec350.conf`.
1. Make sure to move the file to the correct location. Restart the logging service on log01. Our changes can then be tested from web01 by running `logger -t <test-text>`. If the logger message pops up in `/var/log/remote-syslog/web01-william/...` then our changes worked.

## web01 and fw01 AuthPriv Logging
1. On web01:
    1. Edit the sec.350.conf file on web01, add in `authpriv.* @172.16.50.5`. Save the file and restart rsyslog.
1. On fw01:
    1. `config`
    1. `set system syslog host 172.16.50.5 facility authpriv level info`
    1. `commit`
    1. `save`
    1. Log out and back in. 
1. Once both those are done, you can test by incorrectly logging in to those servers and then checking logs on log01.

## Splunk on log01
Splunk captures, indexes and correlates real-time data in a searchable repository from which it can generate graphs, reports, alerts, dashboards and visualizations. We will use this is analyze the logs within our network. 
1. Copy over Splunk to log01 using `wget -c http://10.0.17.3/sec350/splunk-8.0.5.rpm`
1. Install the file using `rpm -ivh splunk-8.0.5.rpm`
1. Then all that's left to do is start Splunk:
    1. `cd /opt/splunk/bin`
    1. `./splunk start --accept-license` 
    1. `./splunk enable boot-start`
    1. Allow the WebUI port of 8000/tcp through the firewall.
1. Now you should be able to access the Splunk GUI online at 172.16.50.5:8000.
1. Navigate to Settings -> Data Inputs -> Files and Directories -> New Local File and Directory. Set your File or Directory to `/var/log/remote-syslog`. Make sure to select a source type of linux_messages_syslog, Segment in path of 4, and App Context to the (appsbrowser), you also want to create a new index called remote-syslog.
1. If everything was followed correctly, you should be able to access your logs in Splunk by searching `index="remote-syslog"`.


###### [Link to Lab](https://docs.google.com/document/d/1mp0JZNgyumP9dyyGDsfrjgwjqwirhMi8zwnAqeYDIMo/edit#)