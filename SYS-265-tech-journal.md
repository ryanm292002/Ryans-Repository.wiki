# lab 00 
This was a repeat and rebuild step for step from last semesters build, sys 255.

The only thing that really stumped me was I could ping to and from fw01 and ad01 by hostname and address but I could only ping from wks01 and mgmt01, I eventually figured out I had to make a firewall rule to allow incoming icmpv4 echo requests (ping), after that it all worked, I spent a ton of time thinking something was wrong with my reverse lookup zone in dns. 

Heres where I found the solution of why I couldnt ping to my wks01 and mgmt01: https://community.spiceworks.com/topic/432705-unable-to-ping-client-pc

topic to better study: **Powershell commands and its many filters** 

Get-DnsServerResourceRecord : https://docs.microsoft.com/en-us/powershell/module/dnsserver/get-dnsserverresourcerecord?view=windowsserver2022-ps
you can also add records using add-DnsServerResourceRecord

display user : https://docs.microsoft.com/en-us/powershell/module/activedirectory/get-aduser?view=windowsserver2022-ps

How to find all zones, and find ptr records in powershell
![image](https://user-images.githubusercontent.com/71150667/150810557-8c1cb451-9966-400c-b70f-6ceb9b7d78c0.png)


# Lab - Network Management

- Lab was all about configuring snmp, we configured snmp on the firewall through pfsense with the snmp daemon, then also installed it both on the nmon and web centos servers. 

- There was a lot of refreshers with setting up and configuring the centos devices, one thing is to rememeber is you join domains on linux devices through realMD, which I have the tutorial for in my SYS255 tech journal

- Install snmp on Centos 7:  **sudo yum install net-snmp-utils** (thats for clients only) add "net-snmp" when installing snmp **server**

- How to use snmp (Centos commands): test **nslookup** then **snmpwalk -Os -c "community tag"  -v2c "hostname of what device your trying to snmp query" **

-Config file and setting up SNMP server:

![image](https://user-images.githubusercontent.com/71150667/151713619-d819f2b2-6019-4e57-bfa8-4c96dd959a8c.png)

-Install snmp on windows device (specifically in this case a server core active directory) through the server manager , make sure to allow remote event log management or you wont be able to look at services on a remote devices:
![image](https://user-images.githubusercontent.com/71150667/151713728-c7943154-76b5-4bbd-aaa0-90e8a731b269.png)

- Configure SNMP security tab and simply add the community tag and allow packets from your SNMP server

# Docker lab
 

