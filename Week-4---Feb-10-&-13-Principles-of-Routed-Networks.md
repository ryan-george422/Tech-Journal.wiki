# 8-1 Introduction

**Cisco IOS (Internetwork Operating System):** The embedded operating environment within Cisco routers for configuration. It consists mainly of command line interface for inputting instructions to configure the interface.

# 8-2 Router Fundamentals

LANs are not necessarily restricted in size. A LAN can have many computers interconnected over multiple devices. You can even have multiple LANs underneath one LAN connected through switches.

Having too many computers in a LAN can cause performance issues though since switches are layer 2 devices and do not by default separate broadcast domains.

**Broadcast Domain:** This is a domain in which any broadcast sent out on the network is seen by all hosts on the domain. VLANs are being introduced to interconnect LANs.

**Flat Network:** A Network with multiple LANs interconnected at the layer 2 level in which the LANs share the same broadcast domain. This is typically avoided as network response time decreases drastically. Layer 3 devices help with this.

## Layer 3 Networks

Hosts are interconnected with a switch allowing data to be exchanged within a LAN without data being routed to other networks. 

The broadcast domain of one LAN is not isolated from another LAN’s broadcast domain. To break these up and provide network routing is to bring in routing networking creating a routed network.

**Routed Network:** This consists of using layer 3 addressing for selecting routes to forward data packets also called a layer 3 network. These are interconnected to other LANs and other networks to isolate broadcast domains. Packet delivery is achieved by handing off data to adjacent routers until a packet reaches its final destination.

Applying the subnet to a destination  address shows that the final destination is different. 

**Default Gateway Address:** This is the IP address of a networking device used to forward data that needs to exit the LAN.

**Gateway:** A networking device that enables data to enter and exit a LAN and that the gateway is where the host computers forward data packets that need to exit the LAN.

**Routing Table:**  This is a list of the possible networks that can be used to route the data packets. Alternative data paths are usually provided so that a new route can be selected and data delivery can be maintained even if a network route is down.

**Next Hop Address:** This is the IP address of the next networking device that can be used to forward a data packet to its destination.

# 8-3 The Router’s User EXEC Mode

# 8-4 The Router’s Privileged EXEC Mode