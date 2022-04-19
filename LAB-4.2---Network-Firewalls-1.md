## Overview and Reflection
In this lab we were tasked with shutting down and managing the traffic between all of our different networks. We established connections between WAN and DMZ, DMZ and LAN, WAN and LAN, and LAN and MGMT. With all of these connections we allowed them through the firewalls both ways. As well as configuring all of these zones we had to update both of our VyOS machines. I didn't run into many walls in this lab, however I think the hardest thing was just keeping track of everything. I was having a tough time remembering what zones apply to which rules as well as what rules to define. I think if I were to do this again I would lay everything out in a spreadsheet or something similar as I feel as if that would help me visualize everything. 


### Updating VyOS
--------
The first task for this lab was to update our VyOS machines. The reason we are doing this is because there was a logging issue in the image that we were using. We are updating our systems to vyos-1.4-rolling-202202030910. To do this run the command `add system image https://s3.amazonaws.com/s3-us.vyos.io/rolling/current/vyos-1.4-rolling-202202030910-amd64.iso`. The URL seen is the URL to the iso mentioned before. If a different image is desired, it is as easy as changing the URL to the desired image. 

### Enabling and Configuring RIP 
-------
The act of enabling rip in VyOS is a fairly simple one. To do this you first must enable it on the desired interface with the command `set protocols rip interface <interface>`. Following this you need to specify the network you would like to advertise to with the command `set protocols rip network <network>`. 

### Firewall Rule Creation
-------
For this section I will be using the rules created in the LAN-to-DMZ firewall as an example of crafting rules. For this firewall we were tasked with creating a rule that allows traffic coming from LAN over 80/tcp to web01 through the firewall. Then we had to let established connection back through the firewall. To start we will need to the run the command `set firewall name LAN-to-DMZ rule 10 action accept`. Following this we need to give the firewall target address where we want this traffic to go, in this case it is web01. To do this run the command `set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3`. Following this we have to define the type of traffic we want to allow through which in this case is 80/tcp. To do this first run the command `set firewall name LAN-to-DMZ rule 10 destination port 80` and then `set firewall name LAN-to-DMZ rule 10 protocol tcp`. Finally, it is a good idea to give your rules a description so you know what they are for. To do this run the command `set firewall name LAN-to-DMZ rule 10 description "DESCRIPTION HERE"`. 

### Firewall Zone Creation 
--------
The creation of zones and zone policies in VyOS is a fairly simple process. First run the command `set zone policy zone WAN interface eth0`. This command will create the WAN zone and link that to the eth0 interface. To link zones to firewalls you can run the command `set zone-policy zone LAN from MGMT firewall name LAN-to-MGMT`. If you would like traffic to be able to flow both ways through your firewalls you need to run the same command with the interfaces switched, for example `set zone-policy zone MGMT from LAN firewall name MGMT-to-LAN`. 