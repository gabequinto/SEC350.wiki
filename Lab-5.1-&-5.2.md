### Overview
-------
Starting with Lab 5.1, we were tasked with logging various firewall activities such as ssh connections and logger tests. We were then tasked with creating a firewall rule to allow ssh from mgmt01 to web01. We were then tasked with creating a firewall rule to allow 123/udp through the firewall. Moving on to Lab 5.2 we were first tasked with manually ensuring our time on the mgmt01 server was correct. I will have a section below that lays out the commands required to do this. We were then tasked with installing ADDS and DNS services on our mgmt01 machine and creating DNS records for several of our systems. I will have a section below on how to install ADDS/DNS service and add PTR records over PowerShell. Following this we were tasked with logging security events on our windows machines using sidecar. 
### Reflection
------
This lab was fun but a bit challenging. My previous SYS classes prepared me pretty well for this lab as I had to work inside of Windows Server Manager a lot in those classes. Adding DNS records feels very second nature and navigating through the server manager feels that way as well. I will say that I had to refresh myself on how to download ADDS and DNS through PowerShell. I will have the commands to do that in the link below. Moving on to later in the lab, I had an issue with sidecar not showing in the gui after I started it. In the end I ended up having to manually insert my API token and http address into the sidecar configuration as they were not being inserted over the command line. 

### Installation of ADDS and DNS over PowerShell
------
To install ADDS and DNS over PowerShell, first run the command `Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools`. Following this, run the command `Install-ADDSForest -CreateDNSDelegation:$false -DatabasePath 'C:\Windows\NTDS' -DomainMode 'Win2012R2' -DomainName 'gabe.local' -ForestMode 'Win2012R2' -InstallDns:$true -LogPath 'C:\Windows\NTDS' -NoRebootOnCompletion:$false -SysvolPath 'C:\Windows\SYSVOL' -Force:$true -SafeModeAdministratorPassword (ConvertTo-SecureString -String 'P@ssw0rd' -Force -AsPlainText)`. 

Now that DNS services are installed you can also add a PRT DNS record using the command `Add-DnsServerResourceRecordPtr -Name "<LastOctectOfIP>" -ZoneName "<FirstThreeOctetsOfIP>.in-addr.arpa" -AllowUpdateAny -TimeToLive 01:00:00 -AgeRecord -PtrDomainName "<Hostname.domain" `. 


### Sidecar Installation and Configuration
-------
Before installing sidecar we first need to make a new input in Graylog. Create a new Beats input and leave all of the defaults. For this lab the title was 'winlogbeat' but that can change. Next we will install Sidecar on our mgmt01 machine. To install Sidecar first launch an administrator PowerShell prompt. It would be a good idea to make a new directory for this, to do that run the command `mkdir C:<name>`. Navigate into that 