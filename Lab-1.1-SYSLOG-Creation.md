For this stage in the lab we were tasked with creating a syslog server and client. First starting on the server you must allow ports 514/tcp and 514/udp through the firewall. To do this , on the server which in our case was the machine log01, run the commands `sudo firewall-cmd --zone=public --permanent --add-port=514/udp` `sudo firewall-cmd --zone=public --permanent --add-port=514/tcp` and finally reload the firewall using the command `sudo firewall-cmd --reload`. Continuing on log01, open the file `/etc/rsyslog.conf` which your preferred text editor, personally I use VI. Inside of this file there are four lines that need to be uncommented. These lines are: 
* * `$ModLoad imudp` 
* `$UDPServerRun 514` 
* `$ModLoad imtcp` 
* `$InputTCPServerRun 514`