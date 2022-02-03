For this lab we were tasked with installing and configuration Graylog. To start, I was installing this on a Centos 7 system. First I had to install java and we used version 11 for this lab. First run the command `sudo yum install java-11-openjdk-headless.x86_64`. Next for a later step it is important to install "pwgen". First run the command `sudo yum install epel-release` and then `sudo yum install pwgen`. 

### MongoDB
------

Next we need to install MongoDB. To do this create the file `/ect/yum.repos.d/mongodb-org.repo` using your preferred text editor. Once that file is created enter the following inside:   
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


### ElasticSearch
------
Next we will install ElasticSearch. First run the command `rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch` to install the GPG key. Next, like we did with MongoDB, we will have to add a repository file. To do this create the file `/etc/yum.repos.d/elasticsearch.repo` with your preferred text editor. Next add the following to that file: 

`[elasticsearch-7.x]`  
`name=Elasticsearch repository for 7.x packages`  
`baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum`  
`gpgcheck=1`  
`gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch`  
`enabled=1`  
`autorefresh=1`  
`type=rpm-md`  

Following this we are able to install ElasticSearch with the command `sudo yum install elasticsearch-oss`. Next we have to modify the ElasticSearch configuration file. Open the file `/etc/elasticsearch/elasticearch.yml` with your preferred text editor. Once inside the file uncomment the line `action.auto_create_index: false`. Following this run the following commands: 

`sudo tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT`  
`cluster.name: graylog`  
`action.auto_create_index: false`  
`EOT`  

We are now ready to start the ElasticSearch service. To do this run the following commands: 

`sudo systemctl daemon-reload`  
`sudo systemctl enable elasticsearch.service`  
`sudo systemctl restart elasticsearch.service`  

Once finished, you can check if the service is running by running the command `sudo systemctl --type=service --state=active | grep elasticsearch`. 

### GrayLog
------
Following this we are now ready to install graylog. First we need to install the Graylog repository configuration along with Graylog. To do this run the commands `sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm` and `sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins`. Note that if you don't want to install the added plugins you can run the command `sudo yum install graylog-server` instead. Next we need to configure the file `/etc/graylog/server/server.conf`. First we need to add a password to the fields `password_secret` and `root_password_sha2`. These fields are both required for Graylog to run. To add a password to the `password_secret` field run the commands:

`SECRET=$(pwgen -s 96 1)`  
`sudo -E sed -i -e 's/password_secret =.*/password_secret = '$SECRET'/' /etc/graylog/server/server.conf`  

Next we will add a password to the `root_password_sha2` field. To do this run the following commands:

`PASSWORD=$(echo -n password | sha256sum | awk '{print $1}')`  
`sudo -E sed -i -e 's/root_password_sha2 =.*/root_password_sha2 = '$PASSWORD'/' /etc/graylog/server/server.conf`  

Following this, the last step is to change the `http_bind_address`. To do this open the configuration file `/etc/graylog/server/server.conf` and search for the field `http_bind_address`. Next add the IP address of the machine Graylog is running on. For example, I filled this field with the following:

`http_bind_address=172.16.50.5:9000`

Now that this is finished we can finally start Graylog. To do this run the following commands:

`sudo systemctl daemon-reload`  
`sudo systemctl enable graylog-server.service`  
`sudo systemctl start graylog-server.service`  

To check if the service is running run the command `sudo systemctl --type=service --state=active | grep graylog`. 


With all of the installation set up it is now time to make some configurations to the machines. First, on log01 which is the machine Graylog is installed on, we need to allow port 9000/tcp through the firewall. To do this run the command `sudo firewall-cmd --permanent --add-port=9000/tcp`. We also have to allow port 1514/udp so run the same command again, this time replacing `9000/tcp` with `1514/udp`. Than reload the firewall using the command `sudo firewall-cmd --reload`. Next on web01 which is the client machine we have to change some of the configurations made previously. To do this open `/etc/rsyslog.d/sec350.conf` and add port 1514 as seen in the example below. 

`user.notice @172.16.50.5:1514`    
`authpriv.* @172.16.50.5:1514`    

Following those adjustments you must restart the syslog service by running the command `systemctl restart rsyslog`. 

It is finally time to connect to the Graylog application. To connect to the Graylog server navigate to the same address you used for the http_bind_address. For example I went to `http://172.16.50.5:9000`. From there navigate to System>Input. On this screen there will be a drop down menu asking to select input. Choose the last option "Syslog UDP". From there select "Launch new Input" and configure the same settings as the following:

`allow_override_date: true`    
`bind_address: 0.0.0.0`  
`expand_structured_data: false`  
`force_rdns: false`  
`number_worker_threads: 2`    
`override_source: N/A`     
`port: 1514`    
`recv_buffer_size: 262144`    
`store_full_message: true`   

Now you should be all set and ready to log.  




