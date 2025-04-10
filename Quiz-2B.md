<html>
<body>
<!--StartFragment--><h1><strong>Routing</strong></h1>
<p>Router tables need:</p>
<ol>
<li>Network Addresses: the address of a network</li>
<li>Subnet masks: The subnet mask for that network to know the number of bits in the Net ID</li>
<li>Next Hop: IP addresses of a neighboring router it can send the packet to reach the network</li>
<li>Interface: which of the physical interfaces it can send the packets out of to the next hop.</li>
</ol>
<p>Routing tables can be either static or dynamic. Static ones do not scale well but are set.</p>
<p><strong>Routing Protocols:</strong> These allow routers to “talk” to each other</p>
<p>Broadcast Domains and the Need for Routing</p>
<p><strong>RIP:</strong> Routing information Protocol (Non-Multicast)</p>
<p>Difference between switching and routing tables</p>
<p>Contents of a routing table</p>
<p>Static vs Dynamic Routing</p>
<p>General config steps for static routing (do not need to memorize commands)</p>
<p>Benefits of Dynamic Routing</p>
<p>Routing Protocols as a Protocol</p>
<p><strong>IGP:</strong> Used to refer to the process running on routers inside an organization’s network. Widely used is RIPv2, OSPF, and ISIS</p>
<p><strong>EGP:</strong> Is used to refer to the process running between routers bordering directly connected ISP networks. Used for scaling large networks with limited failure and has defined boundaries. Control reachability of prefixes.</p>
<p>Distance Vector vs. Link State</p>
<p>RIPv2 general description of how it works</p>
<p>RIPv2 is multicast</p>
<p>Distance Vector- Like RIP v2!
Routers send out broadcasts/multicasts with their routing table
Other routers listen, and update their tables accordingly
Typically send tables every 30-60 seconds</p>
<p>Routing preference is based solely on Hops (how many routers between networks)</p>
<p>Very easy to configure – great for simple/smaller networks – but…</p>
<p>Noisy (lot’s of broadcasts), slow to converge, does not scale to large or complex networks</p>
<p>Enable RIP by using the router rip global config command
R1(config)# router rip
Instruct the router to use RIPv2 with the version 2 command
R1(config-router)# version 2
Telling RIP which connected networks to advertise by using one or more network commands.
R1(router-config)#network 192.168.3.0
R1(router-config)#network 192.168.1.0</p>
<p>RIPv2 general description of how to configure</p>
<h1><strong>VLANs</strong></h1>
<p><strong>Definition of VLAN:</strong>  These are a group of devices that can communicate on one or more LANs that are configured to communicate as if they are on a singular wire even when on different segments. VLANs are logical.</p>
<p><strong>VLANs:</strong> Define broadcast domains at layer 2.</p>
<p><strong>Broadcast Domain:</strong> This is the set of all devices that will receive broadcast frames originating from any device, though typically bound to routers they don’t have to be.</p>
<p>Benefits of VLANs</p>
<p><strong>VLANs and layer 3:</strong> Traffic cannot pass directly to another VLAN within a switch or another switch as a layer 3 switch or router is required. VLANs are associated with IP subnetworks.</p>
<p><strong>Access Port:</strong>  This is typically used for end-devices as it can only be assigned a singular VLAN.</p>
<p><strong>Trunk Port:</strong> This type of port can carry multiple VLANs and are used to connect to switches as VLANs can span multiple switches. Each port tags the packets with VLAN id numbers and id numbers must be consistent</p>
<p>VLANs can span multiple switches if trunked.</p>
<h1><strong>Wireless Networking</strong></h1>
<h2><strong>802.11 Wireless Standards</strong></h2>
<p>These are how bits move in the air wireless and allows for easier network expansion, increased mobility and collaboration. 802.11 is also more easily scalable.</p>
<p>802.11 is wireless LAN there are multiple components to it</p>
<p>DSSS - Direct Sequence Spread Spectrum</p>
<p>FHSS – Frequency Hopping Spread Spectrum (Not widely Used)</p>
<p>OFDM – Orthogonal Frequency Division Multiplexing.</p>
<p>Wireless Management protocols and services are:</p>
<ol>
<li>Authentication</li>
<li>Association</li>
<li>Data Delivery</li>
<li>Privacy</li>
</ol>

IEEE Standard | 802.11a | 802.11b | 802.11g | 802.11n | 802.11ac | 802.11ax
-- | -- | -- | -- | -- | -- | --
Year | 1999 | 1999 | 2003 | 2009 | 2014 | 2019
Frequency | 5 Ghz | 2.4 Ghz | 2.4 Ghz | 2.4 & 5 GHz | 2.4 & 5 GHz | 2.4 & 5 GHz
Maximum Data Rate | 54 Mbps | 11 Mbps | 54 Mbps | 600 Mbps | 1.3 Gbps | 10 -12 Gbps
  |   |   |   |   |   |  


<p><strong>Access Point</strong>: Transmitter and receiver of data that connects to a LAN.</p>
<p><strong>SSID</strong>: Similar to VLANs for wireless networks, This is the service set identifier to identify what wireless data traffic is allowed to connect and is named. Access points use the SSID to determine if clients can become members and associated members are in the association.</p>
<p><strong>WI-FI Channels</strong>: These are channels for each radio band of wireless internet to be allocated to. This is to prevent collisions as well dead-zones. These are given to access points. Under this there is 5 GHz and 2.4 GHz The more channels the less bandwidth.</p>
<p><strong>2.4 GHz Range</strong>: Smaller and is spaced 5 MHz apart from adjacent channels and has channels 1, 6, and 11 usable despite having 11 channels each 20 MHz wide at a total bandwidth of 100 MHz</p>
<p><strong>5 GHz Range:</strong> 5170 MHz - 5815 MHz Channels 36, 40, 44, 48 ,52 ,56 ,60 ,64, 100, 104,108 - 144 , 149 - 161,</p>
<p>WI-FI Security (WPA2): Provides authentication and encryption and consists of a password. Not the newest standard.</p>
<!-- notionvc: e9a53580-a02a-4a0c-99f5-136ff1e2c72f --><!--EndFragment-->
</body>
</html>






































































