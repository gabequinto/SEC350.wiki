### FW01-config
------
(FW01)[https://github.com/gabequinto/SEC350/wiki/FW01-config]

### NGINX Ubuntu Install
`sudo apt udpate`  
`sudo apt install nginx`  
`sudo ufw app list`  
`sudo ufw allow 'Nginx HTTP'`    
`sudo ufw status`  
`systemctl status nginx`    

### Windows to Powershell Passwordless login  
Windows Machine:    
`ssh-keygen.exe`  
`type.\id_rsa.pub | ssh user@targetmachine "cat >> ~/.ssh/authorized_keys"`  
  

Linux Machine:  
If no '.ssh' directory:  
`mkdir .ssh`   