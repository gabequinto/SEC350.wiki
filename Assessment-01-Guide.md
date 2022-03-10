### FW01-config
------
[FW01](https://github.com/gabequinto/SEC350/wiki/FW01-config)

### Export firewall config
------
`show config commands | grep -v "syslog globalb:ntp|login:console:config|hw-id|loopback|conntrack"`  

### NGINX Ubuntu Install
------
`sudo apt udpate`  
`sudo apt install nginx`  
`sudo ufw app list`  
`sudo ufw allow 'Nginx HTTP'`    
`sudo ufw status`  
`systemctl status nginx`    

#If dns error see https://askubuntu.com/questions/91543/apt-get-update-fails-to-fetch-files-temporary-failure-resolving-error

#### NGINX Custom Webpage
------
`sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/gabe`  

`sudo vi /etc/nginx/sites-available/gabe`  


         server {    
  
                 listen 80 ;  

                 listen [::] :80 ;    

                 root /var/www/html;   

                 index index.html index.html index.nginx-debian.html;

                 server_name gabe.local www.gabe.local

                 location / {
                         try_files $uri $uri/ =404;
                 }
         } 

#create a symbolic link  
`sudo ln -s /etc/nginx/sites-available/gabe /etc/nginx/sites-enabled/`  

`cd /var/www/html` 
 
`sudo vi index.html`  
           
           <h1>Gabes Site</h1>

           <p> Welcome to Gabes SEC350 webpage</p>

`sudo systemctl restart nginx`  


### Windows to Powershell Passwordless login  
------
Windows Machine:    
`ssh-keygen.exe`  
`type.\id_rsa.pub | ssh user@targetmachine "cat >> ~/.ssh/authorized_keys"`  
  

Linux Machine:  
If no '.ssh' directory:  
`mkdir .ssh`   

### Ubuntu DHCP Server
------
resource here: https://ubuntu.com/server/docs/network-dhcp  
`sudo apt install isc-dhcp-server`    

`sudo vi /etc/default/isc-dhcp-server`

add ens160 to interface  

`sudo vi /etc/dhcp/dhcpd.conf`

#In dhcpd.conf uncomment authoritative;

         subnet 172.16.150.0 255.255.255.0 {
            range 172.16.150.50 172.16.150.0
            option domain-name-servers 172.16.150.2;
            option domain-name "gabe.local";
            option subnet-mask 255.255.255.0;
            option routers 172.16.150.2;
            option broadcast-address 172.16.150.255;
            default-lease-time 600;
            max-lease-time 7200;
         }
#### Log DHCP Events
-------
Edit '/etc/rsyslog.conf'    

Under 'RULES' section  

          if $programname == 'dhcpd' then {   
             action(type="omfile" file="/var/log/dhcpd.log")  
          # if $syslogseverity >=4 then stop #warning  
          # if $syslogseverity >=5 then stop #notice  
            if $syslogseverity >=6 then stop #info  
            if $msg contains 'incoming update is less critical than outgoing update' then  
           stop      
           }   

In '/etc/dhcp/dhcpd.conf'  

Uncomment line:  

`#log-facility local7;`  

In '/etc/rsyslog.d/sec350.conf'

add `local7,auth,authpriv.* @172.165.200.10:1514;RSYSLOG_SyslogProtocl23Format`  

`sudo systemctl restart rsyslog`  

### Netplan Config
-------
[here](https://github.com/gabequinto/SEC350/blob/main/00-installer-config.yaml)

### Adding a sudo user on Ubuntu
--------
`adduser gabe`  
#In /etc/sudoers.tmp after `root ALL=(ALL:ALL) ALL`  
#add line   
`gabe ALL=(ALL:ALL)ALL`  
