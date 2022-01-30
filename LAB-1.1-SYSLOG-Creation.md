For this stage in the lab we were tasked with creating a syslog server and client. First starting on the server you must allow ports 514/tcp and 514/udp through the firewall. To do this , on the server which in our case was the machine log01, run the commands `sudo firewall-cmd --zone=public --permanent --add-port=514/udp` `sudo firewall-cmd --zone=public --permanent --add-port=514/tcp` and finally reload the firewall using the command `sudo firewall-cmd --reload`. Continuing on log01, open the file `/etc/rsyslog.conf` which your preferred text editor, personally I use VI. Inside of this file there are four lines that need to be uncommented. These lines are: 
* `$ModLoad imudp` 
* `$UDPServerRun 514` 
* `$ModLoad imtcp` 
* `$InputTCPServerRun 514`

If you would like to check to see if rsyslog is listening on those ports as intended, you can run the command `netstat -tupan | grep 514`. Finally we will know hop over to the client machine to finished the configuration. On the client machine create the following file with your preferred text editor, "/etc/rsyslog.d/YOURFILENAME.conf". In this class we used the file name sec350.conf. Inside of this file will just be one line which is `user.notice @SERVERSIPADDRESS`. For example, in this class that line read `user.notice @172.16.50.5`. Once this file is created restart the rsyslog service on the client machine and everything should be set up and working as intended. 

### LAB 2.1 Appendix
------
In Lab 2.1 we were tasked with creating better storage and organization for our logs. This appendix will cover that part of the lab. First we need to comment out the lines that were uncommented above. To do this open the file `/etc/rsyslog.conf` and comment out the following lines:
* `#$ModLoad imudp` 
* `#$UDPServerRun 514` 
* `#$ModLoad imtcp` 
* `#$InputTCPServerRun 514`

Following this you need to create a file named `03-sec350.conf`. Inside this file enter the following: 

`module(load="imudp")`  
`input(type="imudp" port="514" ruleset="RemoteDevice")`  
`template(name="DynFile" type="string"`  
	`string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"`  
`)`  
`ruleset(name="RemoteDevice"){`  
	`action(type="omfile" dynaFile="DynFile")`  
`}`  

Following this you just need to restart the syslog service by running the command `systemctl restart rsyslog` and your logs should be getting organized. 
