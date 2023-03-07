Today we will do Quiz review and Lab 5-1 review + tech journal review

So what is on the quiz: 
there is essay question ->
it is open classroom material including tech journal and Lab and anything on canvas.

We will focus on the bottom 4 layers of OSI model: 
4 types of topology and know star is the most used. 
validating a valid mac address: we use Hex there is 12 characters, 48 bits so 00:1f:25:1c:ab:42 
letters can be uppercase or lower case the key is 12 hexadecimal semicolons or periods doesn't matter where
<img width="694" alt="osi-model-table" src="
![8a5ba0ae6bccdd57e9019023172bfa96](https://user-images.githubusercontent.com/113065998/223425092-ee8bf1e1-ae22-414e-a4c7-911d7906c40c.jpg)
https://user-images.githubusercontent.com/113065998/223424613-f947dbd0-d082-4f4d-9f20-bf848cfa8ba1.png">


Data link uses MAC network interface controllers NIC. 
physical uses IPv4 or network address.
hub operates in layer 1 
switch is layer 2

THE QUESTION
please briefly describe what ARP (Address Resolution Protocol) do on the LAN. Be very Specific in your writing to show that you fully understand what ARP is and how it works 

notes on that are essentially: protocol or procedure, 
connects changing ip addresses to fixed physical machine address

An IP address is 32 bits long MAC addresses are 48 bits long also MAC address is in the data link layer

determine whether it is on a local ip address or outside. must you broadcast to the getaway if distant or to the LAN. 
Check your arp cache before you do a broadcast by doing arp -a
send a broadcast to everybody one system out there will have a ip address. 
 
arp example: Computer 1 has a packet to send to Computer 2. Through DNS, it determines that Computer 2 has the IP address 192.168.0.55.
To send the message, it also requires Computer 2's [MAC address]. First, Computer 1 uses a cached ARP table to look up 192.168.0.55 for any existing records of Computer 2's MAC address (00:EB:24:B2:05:AC). If the MAC address is found, it sends an Ethernet [frame] containing the IP packet onto the link with the destination address 00:EB:24:B2:05:AC. If the cache did not produce a result for 192.168.0.55, Computer 1 has to send a broadcast ARP request message (destination FF:FF:FF:FF:FF:FF MAC address), which is accepted by all computers on the local network, requesting an answer for 192.168.0.55.

Computer 2 responds with an ARP response message containing its MAC and IP addresses. As part of fielding the request, Computer 2 may insert an entry for Computer 1 into its ARP table for future use.

