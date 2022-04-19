### Overview
--------
For this lab we were tasked with configuring a WireGuard VPN on our Traveler system. We are doing this so we have a secure connection to our sensitive systems on our MGMT network. We first had to install WireGuard on our traveler system. From there we had to configure our firewalls WireGuard client. Following this we had to finish configuration of our WireGuard client on our traveler system and then go back to our firewall to create the appropriate zones and rules. Finally, we had to allow RDP on our MGMT machine and everything was set to go. 

### Traveler Configuration
------
We were given this link (https://www.wireguard.com/install/) to download WireGuard on our windows system. Following this we were tasked with creating a tunnel named 'mgmt-vpn' and configuring it as follows:

### Edge01 Configuration
------
To configure WireGuard on edge01, I ran the following commands:

            set interfaces wireguard wg0 address '10.0.99.1/24'
            set interfaces wireguard wg0 peer traveler-gabe allowed-ips '10.0.99.100/32'
            set interfaces wireguard wg0 peer traveler-gabe public-key traveler-key-goes-here
            set interfaces wireguard wg0 port '51820'
            run generate pki wireguard key-pair install interface wg0

#### Firewall Rules
After finishing the WireGuard configuration we needed to allow connection from our WAN to our MGMT system and do this we had to create some new firewall rules. Below I will have all of the commands needed to create the rules and will have an updated edge01 configuration linked below as well. 

##### VPN-to-LAN
             set firewall name VPN-to-LAN default-action 'drop'
             set firewall name VPN-to-LAN rule 1 action 'accept'
             set firewall name VPN-to-LAN rule 10 action 'accept'
             set firewall name VPN-to-LAN rule 10 destination address '172.16.200.11'
             set firewall name VPN-to-LAN rule 10 destination port '3389'
             set firewall name VPN-to-LAN rule 10 protocol 'tcp'
             set firewall name VPN-to-LAN rule 10 source address '10.0.99.100'
##### LAN-to-VPN
             set firewall name LAN-to-VPN default-action 'drop'
             set firewall name LAN-to-VPN rule 1 action 'accept'
             set firewall name LAN-to-VPN rule 1 state established 'enable'

[EDGE-01 CONFIG](https://github.com/gabequinto/SEC350/blob/main/edge01config.md)
### FW-MGMT Configuration
------
This section is for the firewall rule we had to create on our FW-MGMT firewall. This is again just to allow connection from our WAN to our MGMT system. It is just one rule added to our LAN-to-MGMT firewall and I will have the commands needed for this below. I will have the configurations for my FW-MGMT firewall linked below. 

##### LAN-to-MGMT
         set firewall name LAN-to-MGMT default-action 'drop'
         set firewall name LAN-to-MGMT rule 50 action 'accept'
         set firewall name LAN-to-MGMT rule 50 destination address '172.16.200.11'
         set firewall name LAN-to-MGMT rule 50 destination port '3389'
         set firewall name LAN-to-MGMT rule 50 protocol 'tcp'
         set firewall name LAN-to-MGMT rule 50 source address '10.0.99.100'

[FW-MGMT Config](https://github.com/gabequinto/SEC350/blob/main/fw-mgmt.md)
### MGMT01 Configuration
------
To allow RDP from our WAN machine to our MGMT machine we just needed to do one small configuration on our MGMT machine and this is allowing RDP to the computer. To do this, I navigated to the Server Manager and click on the 'Remote Desktop' option. Be default it is disabled, however when you click on it there will be a prompt to enable it and when you select that option it is now enabled. 