### Overview
-------
This lab was a fairly straightforward lab in which we were tasked with setting up SSL for our Nginx webpage. We weren't given a blueprint for this lab and could use any method we want to complete it. I chose to use openSSL on my Nginx box to do this and will have every step that I took below in hopes that it will be easy to recreate this lab. The steps in this article are starting with the assumption that there is already an Nginx server running. 

### Reflection
--------

### Key Creation
------
create key    
`openssl genrsa -des3 -out myhostname.key 4096`  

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

#moving keys to the directory

`sudo cp myhostname.crt /etc/nginx/ssl`
`sudo cp myhostname.key /etc/nginx/ssl`

###### Configuring Nginx for SSL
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
            