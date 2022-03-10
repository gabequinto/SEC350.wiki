### Overview
------
For this lab we were tasked adding a jump box to our network in order to have a box to direct our remote connections. As well as this we were tasked with configuring this machine to send authentication logs to our graylog server and being able to SSH into this machine without needing a password. 

### Reflection
------
The only real problem that I had with the lab is getting the password-less login to actually be password-less. For some reason I still needed a password to SSH into this machine, however I eventually got it working and I'm still unsure as to why it was working when I was first trying. As well I had a small problem with the logs not getting sent but that was only a small typo and nothing serious. 

### Netplan Configuration
------
This jump box was an Ubuntu system meaning we had to configure the network information using Netplan. I will have a link to that [here](https://github.com/gabequinto/SEC350/blob/main/00-installer-config.yaml)

### Authpriv Logging
------
Like I mentioned in the overview for this lab we were tasked with logging auth and authpriv events and sending those to Graylog. To do this is fairly simply. First create a file in the /etc/rsyslog.d directory, for this lab it was named 'sec350.conf'. Following this open it and enter the following `auth,authpriv.* @172.16.200.10:1514;RSYSLOG_SyslogProtocol23Format`. 
### Password-less login
------
To enable password-less login first you have to create a key pair. On the jump system I ran the command `ssh-keygen`. After this I ran the command `ssh-copy-id -i /etc/champuser/.ssh/id_rsa.pub champuser@10.0.17.40` which copies the public key of the jump machine to the target machine. This will allow password-less login from the target machine to the jump machine. 