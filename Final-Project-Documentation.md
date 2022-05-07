### HTTP Access Logs to Loggly
-------
This section is assuming that there is an apache2 server already up and running. First download the script that loggly offers:

`curl -O https://www.loggly.com/install/configure-apache.sh`

Then run the script, make sure to define the subdomain, the customer token, and the username:

`sudo bash configure-apache.sh -a SUBDOMAIN -t TOKEN -u USERNAME` 

Just a note, you may have to enter the root password for the system so make sure you have root privileges when running the script. To view the logs, enter 'tag:apache' into the loggly log search. 

### Windows Logs to Loggly
-------
The first step is to install Nxlog. If you have it installed skip this step, if not, use the link [here](https://nxlog.co/products/nxlog-community-edition/download) and choose the latest windows package. Next navigate to the nxlog.conf file located at `C:\Program Files\nxlog\conf\nxlog.conf` and replace the contents of that file with the content found [here](https://github.com/gabequinto/SEC350/blob/main/nxlog.conf). Next, restart Nxlog using the services tool. To view the logs, enter 'tag:windows' into the loggly log search. 


### Windows File Monitoring to Loggly
---------
To set up Windows File Monitoring on a log file first install and configure Nxlog if not done so already. Next, open 'nxlog.conf' and paste the following content right above the output modules. When entering the file path that you would like to monitor, make sure to do so with escaped backslashes and surrounding it with double quotes. Also one thing to note is that if you want to monitor multiple log files, you will need to create a new input for each file. 

      # Watch your own files.
       <Input MY_INPUT_NAME>
         Module im_file
         File "MY_FILE_PATH"
         SavePos TRUE
         Exec $event = $raw_event;
         Exec to_json();
       </Input>

Next, at the bottom of the 'nxlog.conf' file, you will notice there is a route directive. Add the input name to that like so:

    <Route 1>
      Path MY_INPUT_NAME, internal, eventlog => buffer => out
    </Route>

### Linux Authentication Logs
-------
Like the apache server, Loggly offers a script to automatically configure Rsyslog to send messages to Loggly. First, download and run the script with the following commands:

    curl -O https://www.loggly.com/install/configure-linux.sh
    sudo bash configure-linux.sh -a SUBDOMAIN -t CUSTOMER TOKEN -u USERNAME

If there is an error involving the permissions on `/var/spool/rsyslog` not being correct run the following commands:

    sudo chown -R syslog:adm /var/spool/rsyslog
    sudo chmod -R 644 /var/spool/rsyslog

If there is an error stating that selinux is 'enforcing', use the command `setenforce 0` and then rerun the script. 

### VPN Configuration
-------

#### Firewall Config
------
For our firewall we chose to use Vyos. Please see here for the configuration and rules need to allow the VPN to function. After adding the VPN rules it is time to configure the interface. To do this run the following commands (Note the traveler keys are generated in the Traveler-tg Config section below):

     set interfaces wireguard wg0 address '10.0.99.1/24'
     set interfaces wireguard wg0 peer traveler-yourname allowed-ips '10.0.99.100/32'
     set interfaces wireguard wg0 peer traveler-yourname public-key traveler-key-goes-here
     set interfaces wireguard wg0 port '51820'
     run generate pki wireguard key-pair install interface wg0 

#### Traveler-tg Config
-------
For a VPN we selected to use Wireguard on our traveler-tg system which is running Ubuntu. To install Wireguard use the command `sudo apt install wireguard`. 

Use the command `wg genkey | sudo tee /etc/wireguard/private.key` to generate a private key for Wireguard.   
Next use the command `sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key` to generate the corresponding public key. 


Following this, create a file named 'wg0.conf' and insert the following content:

      [Interface]
      PrivateKey = <TRAVELER PRIVATE KEY>
      Address = 10.0.99.100/32
      [Peer]
      PublicKey = <PEER PUBLIC KEY>
      EndPoint = 10.0.17.113:51820
      AllowedIPs = 10.0.99.1/32, 172.16.200.0/28

Next run the command `sudo wg-quick up wg0` to bring the interface up. If there is a need to bring the interface down use the command `sudo wg-quick down wg0`. 


