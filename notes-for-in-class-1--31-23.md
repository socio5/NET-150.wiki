Today in class...
We learned the most important thing is changing the default name or password of your access point.

We will talk about LAN and ARP
LAN - Local Area Network
NIC - Network Interface Controller

Hubs are dumb layer 1 devices. They send out signals out to everybody
Switches are much more modern devices and are layer 2 devices. They decode input signals and looks at source and destination. They add this to a table they are more smart. Switches build tables by watching packets

MAC table, Lookup table
I would watch a video on how switches work.
Flooding can be a security issue.

ARP for finding other systems MAC 
ARP - Address Resolution Protocol 

Running through a lab: login to kali > run a Wireshark capture > and ping a computer > stop with ctrl c > 

NIC only deals with MAC addresses.
use IP to find MAC address 
you could build up an ARP table by pinging new addresses

arp -a shows all on ARP table.

MAC is only on local area network if you want to connect to something outside you must use the default gateway.


