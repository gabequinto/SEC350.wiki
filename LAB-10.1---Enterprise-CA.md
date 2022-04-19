### Overview
-------
This lab was a fairly straightforward lab in which we were tasked with setting up SSL for our Nginx webpage. We weren't given a blueprint for this lab and could use any method we want to complete it. I chose to use openSSL on my Nginx box to do this and will have every step that I took below in hopes that it will be easy to recreate this lab. The steps in this article are starting with the assumption that there is already an Nginx server running. 

### Rich Firewall Rule
Please note that we were tasked with creating a rich firewall rule on the CA box that allowed for our MGMT box to SSH into our CA box. I didn't use the CA box when completing this lab, however I still wanted to have this in the tech journal as it is a very useful skill to have. To add the rich rule use the command `sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=172.16.200.11/28 source-port port =22 protocol=tcp accept'`. Next run the command `sudo firewall-cmd --reload` to reload the firewall. You can verify that it was added with the command `sudo firewall-cmd --list-rich-rules`. 


### Key Creation
------
###### Create RSA Certificate    
`openssl genrsa -des3 -out myhostname.key 4096`  

###### Create Certificate Signing Request
`openssl req -new -key myhostname.key -out myhostname.csr`

After running this command you will be asked to fill out several different fields, the values below are what was required in the lab, however you can use whatever you need to. 
          
          Country Name: US
          State or Province Name: Vermont
          Locality Name: Burlington
          Organization Name: Champlain College
          Organizational Unit Name: SEC350
          Common Name: nginx01-gabe
          Email Address: admin@sec350.net

###### Creating a password-less key
`cp myhostname.key myhostname.key.pw`     
`openssl rsa -in myhostname.key.pw -out myhostname.key`

###### Signing Key  
`openssl x509 -req -in myhostname.csr -signkey myhostname.key -out myhostname.crt`    

###### Creating a directory to store the keys
`sudo mkdir /etc/nginx/ssl`

###### moving keys to the directory

`sudo cp myhostname.crt /etc/nginx/ssl`  
`sudo cp myhostname.key /etc/nginx/ssl`  

###### Configuring Nginx for TLS
`sudo vim /etc/nginx/sites-available/default`
           
        server {
                listen 443;
                server_name nginx01-gabe;
 
                root /var/www/default;
                index index.html index.htm;

                ssl on;
                ssl_certificate /etc/nginx/ssl/myhostname.crt;
                ssl_certificate_key /etc/nginx/ssl/myhostname.key;

                ssl_session_timeout 5m;

                ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
                ssl_ciphers "HIGH:!aNULL:!MD5 or HIGH:!aNULL:!MD5:!3DES";
                ssl_prefer_server_ciphers on;

                location / {
                        try_files $uri $uri/ =404;
                }
        }

###### Restarting Nginx
`sudo service nginx restart`

### Trusting Certificate on Windows
This section will be explain the method I took to transfer my certificate to my MGMT box and then on the MGMT box trusted it. This was a relatively simple and short process. First, to transfer the certificate I created a python3 server using the command `python3 -m 172.16.50.5 8080`. From there I switched to the MGMT machine and downloaded the certificate from the server. Following this, using an administrator powershell session I ran the command `certutil -addstore -f "ROOT" /path/to/selfsigned.crt` and after running this command you should be all set. 
            