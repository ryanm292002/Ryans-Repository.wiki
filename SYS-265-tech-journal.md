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

Create new sudo user ubuntu:
![image](https://user-images.githubusercontent.com/71150667/153901760-a479831b-43fe-4acf-bd25-a15be132cefa.png)

Adjust network on ubuntu server:
![image](https://user-images.githubusercontent.com/71150667/153902056-ed3b0c99-7a9b-46b0-b1f7-8778b2cf1d2e.png)

upgrade/update packages:
![image](https://user-images.githubusercontent.com/71150667/153902495-5302f10c-2e86-4d85-aa45-aedc57805682.png)

Install Docker
![image](https://user-images.githubusercontent.com/71150667/153902720-5fd061d0-4382-4370-80e8-6a875039af50.png)

Putting user in sudo Docker group
![image](https://user-images.githubusercontent.com/71150667/153902911-94fdc769-d32b-474b-a464-18b10d579ae1.png)

Docker Documentation/tutorial: 
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

Install Docker Compose: 
![image](https://user-images.githubusercontent.com/71150667/153903134-037b3f6e-3e3c-4f6c-b862-be13d7745260.png)

Example of Docker Run command:
![image](https://user-images.githubusercontent.com/71150667/153903362-5291c467-2754-48f3-970e-941962008ad9.png)

Configuring WordPress on ubuntu with docker:
1.
![image](https://user-images.githubusercontent.com/71150667/153903553-4d8a687b-47cc-4174-8c64-28ffee5312b0.png)
2.
![image](https://user-images.githubusercontent.com/71150667/153903727-6d4a3939-de0d-4eb2-bd91-e0068cb45fe5.png)

# Git and linux script lab\

When doing git clone you just wanna do the link of your repository, the URL in the browser search tab

0. git pull
1. git add
2. git commit -m 'message'
3. git push
git status is also helpful if you're lost

-create subdirectories into new directory:
![image](https://user-images.githubusercontent.com/71150667/156273201-bf2df7c1-9764-42f3-9b93-24ca675a2aa7.png)

rsa keypair:
![image](https://user-images.githubusercontent.com/71150667/156273348-37d5d2cb-442e-4de6-bf44-1d934d0f2931.png)

new  ssh user script (run script with name of user you want to create):
https://github.com/ryanm292002/Ryans-Repository/blob/master/SYS265/linux/centos7/secure-ssh.sh

# Ansible lab

For networking, use nmtui on linux devices or run:
"sudo ip addr add 10.102.66.200/24 dev enp0s25"

sudo user on ubuntu:
![image](https://user-images.githubusercontent.com/71150667/156274176-788a5e06-37f8-4e61-a414-e2d28ab0ca8c.png)

sudo su - 'name of user'
^allows you to switch to specified user

Install Ansible:
sudo apt install ansible sshpass python3-paramiko

Ansible ping ad hoc: 
![image](https://user-images.githubusercontent.com/71150667/156274458-08eaf814-f670-4a28-9661-b40cc54349d4.png)

Ansible id ad hoc: 
![image](https://user-images.githubusercontent.com/71150667/156274403-0f94c420-766a-408f-8817-fc7bdd595a34.png)

Ansible-galaxy download (webmin used as example):
![image](https://user-images.githubusercontent.com/71150667/156274555-b60cc66a-dcf4-4461-8efa-6bbf8dd04090.png)

Ansible playbook example (webmin used):
![image](https://user-images.githubusercontent.com/71150667/156274629-848d2857-f0df-4f85-8679-aad07ef4004a.png)

run playbook:
![image](https://user-images.githubusercontent.com/71150667/156274662-6505fea9-d733-49c2-9e93-1a84bf0aaf21.png)

Install SSH from powershell:
1. Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
2. Start-Service sshd
3. Set-Service -Name sshd -StartupType 'Automatic'

Set powershell as default shell when ssh into device:
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

Deploy software on windows devices with win chocolatey (playbook example):
![image](https://user-images.githubusercontent.com/71150667/156274926-51b31145-c8f4-4923-9a82-716cccb855b6.png)


# AD GPO + SW LAB 


 

