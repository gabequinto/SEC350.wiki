### Interface commands
------
set interfaces ethernet eth2 address '172.16.150.2/24'  
set interfaces ethernet eth2 description 'GABE-LAN'  

set service ssh listen-address '172.16.150.2'  

set interfaces ethernet eth0 address '10.0.17.147/24'  
set interfaces ethernet eth0 description 'SEC350-01-WAN'  
set interfaces ethernet eth1 address '172.16.50.2/29'  
set interfaces ethernet eth1 description 'GABE-DMZ'  

### System Commands 1  
------
set system host-name 'fw01-gabe'  
set system name-server '10.0.17.2'  
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  

### Service Commands
set service dns forwarding allow-from '172.16.50.0/29'  
set service dns forwarding allow-from '172.16.150.0/24'  
set service dns forwarding listen-address '172.16.50.2'  
set service dns forwarding listen-address '172.16.150.2'  
set service dns forwarding system  

### Nat Source Commands  
------
set nat source rule 10 description 'NAT FROM DMZ TO WAN'  
set nat source rule 10 outbound-interface 'eth0'  
set nat source rule 10 source address '172.16.50.0/29'  
set nat source rule 10 translation address 'masquerade'  

set nat source rule 15 description 'NAT FROOM LAN TO WAN'  
set nat source rule 15 outbound-interface 'eth0'  
set nat source rule 15 source address '172.16.150.0/24'  
set nat source rule 15 translation address 'masquerade'  

set nat source rule 20 description 'NAT FROM MGMT TO WAN'  
set nat source rule 20 outbound-interface 'eth0'  
set nat source rule 20 source address '172.16.200.0/28'  
set nat source rule 20 translation address 'masquerade'  

### Protocol Commands  
------  
set protocols rip interface eth2  
set protocols rip network '172.16.50.0'  

### NAT Destination Commands
------
set nat destination rule 10 description 'HTTP->WEB01'  
set nat destination rule 10 destination port 80  
set nat destination rule 10 inbound-interface 'eth0'  
set nat destination rule 10 protocol 'tcp'  
set nat destination rule 10 translation address '172.16.50.3'  
set nat destination rule 10 translation port '80'  

set mat destination rule 20 description 'SSH to JUMP'  
set nat destination rule 20 destination port 22  
set nat destination rule 20 inbound-interface 'eth0'  
set nat destination rule 20 protocol 'tcp'  
set nat destination rule 20 translation address '172.16.50.4'  
### Zone Policy 1
------
set zone-policy zone WAN interface 'eth0'  
set zone-policy zone DMZ interface 'eth1'  
set zone-policy zone LAN interface 'eth2'  

# Firewalls

#### WAN-to-DMZ
set firewall name WAN-to-DMZ default-action 'drop'  
set firewall name WAN-to-DMZ enable-default-log  
set firewall name WAN-to-DMZ rule 1 action 'accept'  
set firewall name WAN-to-DMZ rule 1 state established enable  

set firewall name WAN-to-DMZ rule 10 action 'accept'  
set firewall name WAN-to-DMZ rule 10 description 'WAN->80/tcp->web01'  
set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'   
set firewall name WAN-to-DMZ rule 10 destination port '80'    
set firewall name WAN-to-DMZ rule 10 protocol 'tcp'  

#### DMZ-to-WAN
set firewall name DMZ-to-WAN default-action 'drop'  
set firewall name DMZ-to-WAN enable-default-log  
set firewall name DMZ-to-WAN rule 1 action 'accept'  
set firewall name DMZ-to-WAN rule 1 state established enable  
set firewall name DMZ-to-WAN rule 10 action 'accept'  
set firewall name DMZ-to-WAN rule 10 destination port '123'  
set firewall name DMZ-to-WAN rule 10 protocol 'udp'  

#### DMZ-to-LAN
set firewall name DMZ-to-LAN default-action 'drop'  
set firewall name DMZ-to-LAN enable-default-log  
set firewall name DMZ-to-LAN rule 1 action 'accept'  
set firewall name DMZ-to-LAN rule 1 state established 'enable'  
set firewall name DMZ-to-LAN rule 10 action 'accept'  
set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'  
set firewall name DMZ-to-LAN rule 10 destination port '1514'  
set firewall name DMZ-to-LAN rule 10 protocol 'udp'  

#### LAN-to-DMZ
set firewall name LAN-to-DMZ default-action 'drop'  
set firewall name LAN-to-DMZ enable-default-log  
set firewall name LAN-to-DMZ rule 10 action 'accept'  
set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'  
set firewall name LAN-to-DMZ rule 10 destination port '80'  
set firewall name LAN-to-DMZ rule 10 protocol 'tcp'  

set firewall name LAN-to-DMZ rule 20 action 'accept'  
set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'  
set firewall name LAN-to-DMZ rule 20 destination port '22'  
set firewall name LAN-to-DMZ rule 20 protocol 'tcp'  
set firewall name LAN-to-DMZ rule 20 source address '172.16.200.11'  

#### LAN-to-WAN
set firewall name LAN-to-WAN default-action 'drop'    
set firewall name LAN-to-WAN enable-default-log  
set firewall name LAN-to-WAN rule 1 action 'accept'  

#### WAN-to-LAN
set firewall name WAN-to-LAN default-action 'drop'  
set firewall name WAN-to-LAN enable-default-log  
set firewall name WAN-to-LAN rule 1 action 'accept'  
set firewall name WAN-to-LAN rule 1 state established 'enable'  

#### Zone Policy - Firewall
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'  
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'  

set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'  
set zone-policy zone LAN from WAN firweall name 'WNA-to-LAN'  

set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'  
set zone-policy zone WAN from LAN firewall 'LAN-to-WAN'  

### System Commands 2
------
set system syslog host 172.16.200.10 facility kern level 'debug'  
set system syslog host 172.16.200.10 format octet-counted  
set system syslog host 172.16.200.10 port '1514'  

### Wipe Firewall Config
configure  
load /opt/vyatta/etc/config.boot.default  
commit  
Save  

### Save and Load Backup 
Save backup_1  
Load /config/backup_1  