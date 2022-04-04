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