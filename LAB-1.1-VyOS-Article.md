### Vyos Configuration
------
For this class we are using the firewall VyOS. This will be an article on the configuration steps taken during this lab. Before starting configuration you must enter configuration mode using the command `configure`. When you are done your configurations you must enter `commit` and then `save` to save the changes that you made. Then when you are finished your configurations you must enter `exit` to exit configuration mode. I will not include these steps in the following part of this article, just know that you must use these steps whenever configurations are made. First in this lab we were tasked with giving each interface a description and to do this you must enter the command `set interfaces ethernet ethX description Your Description`. Next we were tasked with setting the IP address and subnet mask for each interface. To do this run the command `set interfaces ethernet ethX address IPADDRESS/MASK`. Folling this we had to set the name server for our system. To do this use the command `set system name-server YOURDNSADDRESS`. Our next task was to configure our fw01 system for NAT and DNS forwarding. To do this run the commands: 
* `set nat source rule 10 description "NAT FROM DMZ to WAN"`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.50.0/29`
* `set nat source rule 10 translation address masquerade`

Finally we were tasked with setting fw1 to forward DNS requests from our DMZ. To do this run the commands 
* `set service dns forwarding listen-address 172.16.50.2` 
* `set service dns forwarding allow-from 172.16.50.0/29` 
* `set service dns forwarding system`  
Again make sure to enter `configuration` mode before making any changes and when finished be sure to `commit` and `save`. 

### Lab 2.1 Appendix 
------
In lab 2.1 we were tasked with changing the default password on the VyOS machine. This will be a short section on how to do that. First enter configuration mode with the command `config`. Than run the command `set system login user "username" authentication plaintext-password "password"`. Than just `commit` and `save` and the password will be changed. 