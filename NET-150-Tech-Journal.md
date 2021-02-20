**Lab 1-1 Network Connectivity Testing**

Command prompt can be opened by searching "cmd" in the windows search bar. 

ipconfig- command used to display your current network configuration, ipconfig /all shows the most information

ping- used to test the connection between yours and another network, usually, you just do ping (IP address of the network you're trying to test) 

tracert- used to layout the path of a connection, its shows where the packet goes in between the start and endpoint. Usually, you use it with a website domain or another IP

nslookup-used to find out information about DNS (domain name system), usually, you just do nslookup (the website you want to know about address)

**Lab 2-1 Packet Tracer Intro**
Switches and workstations can be deployed by dragging them from the bottom menu onto your workspace.

You connect devices by again dragging the right wire from the bottom menu and connecting it to the interface on your workstation or network device. 

You can access the cmd of a desktop on a workstation by clicking on it then clicking on the desktop tab. Then there is a cmd option under that desktop tab. 

**Lab 2-2 Observing LAN Activity**
Usually, whatever interface that has the most traffic is the one you want to capture data on

The ICMP filter can be used to find the traffic for a ping command

you find the mac address by clicking on the packet, then there will be a MAC address, if its a ping command there will be a source and a destination MAC

**Lab 3-1 ARP Observation** Lab summary: In this lab, Wireshark was used to analyze an ARP broadcast

Admin CMD can be opened by searching cmd in the search bar and right-clicking and selecting the "run as administrator option"

netsh interface ip delete arpcache - command to clear ARP cache

To view just the ARP packets in your capture, you can enter 'arp' in the filter bar at the top of the Wireshark window and hit Enter

**Lab 3-2 Observing ARP In Packet Tracer** Lab summary:  use Packet Tracer to simulate a small network consisting of 4 computers and a switch.  You will examine the address table of the switch and ARP tables of the computers. Then you will initiate some communication between the machines and watch the frames. 

To assign IP addresses or subnet masks you click on the pc you want to work with, go to the config tab and click on the interface you need to assign the mask/address to

To enter admin mode on a CLI you need to type "enable", it should look like Switch#

To view the MAC address table in the CLI - "show mac-address-table"

**Lab 4-1 Simple Routing Lab** Basic configuration and observation of a routed network

To set a gateway click on the device and go to the config tab, and in the global settings section will be the area to set a gateway

To set different IPs to different interfaces on a multilayer switch simply go to the config tab and click on the interface of the data you want to change on the left side

To enter simulation mode there is a big button on the bottom left, just click it 

You can click the edit filters button to show which types of packets are displayed








