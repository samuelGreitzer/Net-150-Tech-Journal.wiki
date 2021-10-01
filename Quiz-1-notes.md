OSI model
7. Application
6. Presentation
5. Session
4. Transport
3. Network 
2. Data link
1.Physical layer

LAN - Local area network
WAN - wide area network

Topologies

Bus - each computer sits on the same line
Ring - each computer is connected to its neighbor and passes a transmission token around
Mesh - computers are all connected directly to each other
Star- most common. Computers are all connected to a central hub that manages traffic


Router - Layer 3, looks at IP addresses
Switch - Layer 2, looks at MAC addresses. Switches keep a table that tracks which MACs are on which ports
Hub - layer 1, dumb just pushes traffic out all ports

MAC address - physical address. 6 byte (48 bit) value typically represented in hexadecimal. first three bytes are the OUI and assigned to each manufacturer
IP address - Net work address. 4 byte (32 bits) value represented by four decimal values ranging from 0-255
Subnet mask - defines which part of an IP address is unique and which part identifies the network


ARP - protocol devices use to determine the MAC addresses associated with an IP address. The device sends out a packet asking "Who has ___ ip address" and waits for a response

When a computer attempts to send a packet to a device not on its network the packet gets sent up through the default gateway. As the packet travels its source and destination MAC addresses are constantly changing but the source and destination IP addresses remain the same.

Broadcast domain - the network a certain device can ARP to
