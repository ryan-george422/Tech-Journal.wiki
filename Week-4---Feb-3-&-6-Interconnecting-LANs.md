<html>
<body>
<!--StartFragment--><p>LANs led to the desire to connect two or more networks together. In corporations they may have separate networks for different units and sometimes they need to be connected together in Campus networks that are WLANs and/or WANs with multiple LANs externally connected to different buildings.</p>
<h1>The Network Bridge</h1>
<p>A network bridge is used in networks to interconnect LANs through switches access points and bridge ports. We may need them to communicate with networks.</p>
<p>A segment is a section of network separated by bridges, switches, and routers.</p>
<p><strong>A Bridge:</strong> This is a layer 2 device (Data link layer) and uses the MAC addresses to make decisions regarding forwarding data packets and connect two LANs. Bridges monitor all data traffic of each LAN segments connected to each of its individual ports.</p>
<p><strong>Ports:</strong> These are input/output connections on a networking device.</p>
<p><strong>Bridging Table:</strong> A table of MAC addresses and port locations for hosts connected to the bridge ports. They act as intermediaries.</p>
<p><strong>Association:</strong> This indicates that the destination address is for networking device connected to one of the ports on the bridge. This indicates the destination MAC address for a host is connected to one of the ports of the bridge. This capability is only available when there is an associate to isolate data traffic in each segment.</p>
<p>Bridges have problems broadcasted messages though.</p>
<p><strong>Broadcast:</strong> refers to the fact a message is being sent to all computers on the network and all broadcasts in a LAN will go to all hosts within the bridged LANs</p>
<p><strong>ARP (Address Resolution Protocol):</strong> This is a protocol used to map IP addresses to its MAC address. A broadcast is sent to all hosts to map IP addresses based on knowledge of hosts.</p>
<p><strong>Broadcast Storm:</strong> When excessive amounts of broadcasts are forwarded by the bridge degrading network performance. MAC addresses in a bridge table is temporary so they need to be refreshed every so often and are erased if no traffic is present on the port.</p>
<p><strong>ARP Cache:</strong> a temporary storage of MAC addresses recently contacted. This may also be an ARP table which holds the MAC address of a host and enables the message to be sent directly to the MAC address without the computer having to issue an ARP request for a MAC address.</p>
<p><strong>Transparent Bridge:</strong> Interconnects two LANs running the same type of protocol.</p>
<p><strong>Translation Bridge:</strong> This is used to interconnect two LANs that are operating two different networking protocols such as Bus and Token ring.</p>

Advantages | Disadvantages
-- | --
Easy to Install | Really for low traffic areas
Does an excellent job of isolating networks | Forwards broadcasts.
relatively inexpensive |  
can be used to interconnect two LANs with different protocols and hardware |  
Reduces collision domains |  


<p>ARP -a is used to view the contents of the ARP cache</p>
<h1>The Network Switch</h1>
<p>A network switch provides a method for isolating collision domains for interconnected LANs and is considered a layer two device.</p>
<!-- notionvc: 474caa1e-555e-4cc7-9b50-c64986b931a7 --><!--EndFragment-->
</body>
</html>





















