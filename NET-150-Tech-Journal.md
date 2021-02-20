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

**Lab 3-1 ARP Observation**
In this lab, Wireshark was used to analyze an ARP broadcast

Admin CMD can be opened by searching cmd in the search bar and right-clicking and selecting the "run as administrator option"

netsh interface ip delete arpcache - command to clear ARP cache

To view just the ARP packets in your capture, you can enter 'arp' in the filter bar at the top of the Wireshark window and hit Enter

**Lab 3-2 Observing ARP In Packet Tracer**