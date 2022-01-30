For this lab we were tasked with installing and configuration Graylog. To start, I was installing this on a Centos 7 system. First I had to install java and we used version 11 for this lab. First run the command `sudo yum install java-11-openjdk-headless.x86_64`. Next for a later step it is important to install "pwgen". First run the command `sudo yum install epel-release` and then `sudo yum install pwgen`. Next we need to install MongoDB. To do this create the file `/ect/yum.repos.d/mongodb-org.repo` using your preferred text editor. Once that file is created enter the following inside: 
`[mongodb-org-4.2]`      
`name=MongoDB Repository`    
`baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/` 
`gpgcheck=1`     
`enabled=1`     
`gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc`    
  
Once that is complete run the following command `sudo yum install mongodb-org`. Next you are able to start this service with the following commands:  

`sudo systemctl daemon-reload`  
`sudo systemctl enable mongod.service`  
`sudo systemctl start mongod.service`  

To check if the service is running, run the command: `sudo systemctl --type=service --state=active | grep mongod`  