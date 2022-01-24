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

 

