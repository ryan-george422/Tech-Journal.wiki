# Final Examination Notes

Created: April 27, 2025 3:15 AM
AI summary: Key concepts include LAN topologies (star, mesh, ring, bus), network protocols, MAC addresses, the OSI model layers, routing protocols (RIP, IGP, EGP), VLAN benefits, and troubleshooting methodologies for effective network management.
Classes: NET-150 (https://www.notion.so/NET-150-19a61d23b6ef80a690cbf58b1b1c0aba?pvs=21)

4 LAN Topologies

- Star
- Mesh
- Ring
- Bus

General definition of a network protocol

A network protocol is **a set of rules that govern how data is transmitted between devices on a network**. It ensures that devices can communicate effectively, even if they have different hardware or software, by establishing a common language for exchanging information. Insures interoperability.

Physical Address (aka MAC Address)

Addresses that are physically ingrained into the hardware that are unique 48-bit addresses The first 24-bits are unique to the manufacturer called Organizationally Unique Identifier (OUI). 

All MAC Addresses are in Hexadecimal.

Command to view IP configuration in Windows

The main command to view IP configurations is IP Config /all

OSI Model and the general role of each of the 7 layers

Application: This is when protocols are used by applications to communicate data to end users on network services (SMTP)

Presentation: Configures data into an acceptable format via translation through a protocol, encryption, and compression

Session: Manage connections and the opening and closing of sessions between devices

Transport: Handles data transmission between devices using UDP and TCP Protocols

Network: Conducts routing between different networks determining the most efficient pattern  (Contains IP Addresses, Subnet control, etc routers operate here)

Data Link: Handles node-to-node data transfer between devices on the same network (MAC Addresses) (Switches)

Physical: Converts data into bits to carry it across physical network equipment

Role of a "router"

It is mostly to connect networks and facilitate networks between them. It assigns addresses. A router receives and sends data on networks. They operate with IP Addresses.

Network Hub

A network hub is a basic device that broadcasts data received on one port to all other ports. It links multiple computer and devices together.

Network Switch

 a network switch is a more intelligent device that only forwards data to the intended destination device based on its MAC address.

Broadcast Domain

 a logical grouping of devices within a network where all devices can receive broadcast messages. This is layer 2

Default Gateway

the IP address of a router that allows devices on a local network to communicate with devices outside of that network, like the internet. It is a set IP address generally for the main port, it depends on the subnets you set as well.

Purpose and function of ARP

The address resolution protocol is used to map IP addresses to their corresponding MAC addresses on local networks.

IPv4 Addresses

32-bit numbers used to uniquely identify devices on a network. Consisting of four octets 1 byte or 8 bits long.  The last octet is the host address and the others are the network address. IPv6 consists of five classes A through E.

Class A: 0.0.0.0 to 127.255.255.255   Default Subnet 255.0.0.0

Class B: 128.0.0.0 to 191.255.255.255

Class C: 192.0.0.0 to 223.255.255.255

Class D: 224.0.0.0 to 239.255.255.255

# **Class A**

| **Network Bits** | **Subnet Mask** | **Number of Subnets** | **Number of Hosts** |
| --- | --- | --- | --- |
| /8 | 255.0.0.0 | 0 | 16777214 |
| /9 | 255.128.0.0 | 2 (0) | 8388606 |
| /10 | 255.192.0.0 | 4 (2) | 4194302 |
| /11 | 255.224.0.0 | 8 (6) | 2097150 |
| /12 | 255.240.0.0 | 16 (14) | 1048574 |
| /13 | 255.248.0.0 | 32 (30) | 524286 |
| /14 | 255.252.0.0 | 64 (62) | 262142 |
| /15 | 255.254.0.0 | 128 (126) | 131070 |
| /16 | 255.255.0.0 | 256 (254) | 65534 |
| /17 | 255.255.128.0 | 512 (510) | 32766 |
| /18 | 255.255.192.0 | 1024 (1022) | 16382 |
| /19 | 255.255.224.0 | 2048 (2046) | 8190 |
| /20 | 255.255.240.0 | 4096 (4094) | 4094 |
| /21 | 255.255.248.0 | 8192 (8190) | 2046 |
| /22 | 255.255.252.0 | 16384 (16382) | 1022 |
| /23 | 255.255.254.0 | 32768 (32766) | 510 |
| /24 | 255.255.255.0 | 65536 (65534) | 254 |
| /25 | 255.255.255.128 | 131072 (131070) | 126 |
| /26 | 255.255.255.192 | 262144 (262142) | 62 |
| /27 | 255.255.255.224 | 524288 (524286) | 30 |
| /28 | 255.255.255.240 | 1048576 (1048574) | 14 |
| /29 | 255.255.255.248 | 2097152 (2097150) | 6 |
| /30 | 255.255.255.252 | 4194304 (4194302) | 2 |

# **Class B**

| **Network Bits** | **Subnet Mask** | **Number of Subnets** | **Number of Hosts** |
| --- | --- | --- | --- |
| /16 | 255.255.0.0 | 0 | 65534 |
| /17 | 255.255.128.0 | 2 (0) | 32766 |
| /18 | 255.255.192.0 | 4 (2) | 16382 |
| /19 | 255.255.224.0 | 8 (6) | 8190 |
| /20 | 255.255.240.0 | 16 (14) | 4094 |
| /21 | 255.255.248.0 | 32 (30) | 2046 |
| /22 | 255.255.252.0 | 64 (62) | 1022 |
| /23 | 255.255.254.0 | 128 (126) | 510 |
| /24 | 255.255.255.0 | 256 (254) | 254 |
| /25 | 255.255.255.128 | 512 (510) | 126 |
| /26 | 255.255.255.192 | 1024 (1022) | 62 |
| /27 | 255.255.255.224 | 2048 (2046) | 30 |
| /28 | 255.255.255.240 | 4096 (4094) | 14 |
| /29 | 255.255.255.248 | 8192 (8190) | 6 |
| /30 | 255.255.255.252 | 16384 (16382) | 2 |

# **Class C**

| **Network Bits** | **Subnet Mask** | **Number of Subnets** | **Number of Hosts** |
| --- | --- | --- | --- |
| /24 | 255.255.255.0 | 0 | 254 |
| /25 | 255.255.255.128 | 2 (0) | 126 |
| /26 | 255.255.255.192 | 4 (2) | 62 |
| /27 | 255.255.255.224 | 8 (6) | 30 |
| /28 | 255.255.255.240 | 16 (14) | 14 |
| /29 | 255.255.255.248 | 32 (30) | 6 |
| /30 | 255.255.255.252 | 64 (62) | 2 |

# **Class D**

| **CIDR Block** | **Supernet Mask** | **Number of Class C Addresses** | **Number of Hosts** |
| --- | --- | --- | --- |
| /14 | 255.252.0.0 | 1024 | 262144 |
| /15 | 255.254.0.0 | 512 | 131072 |
| /16 | 255.255.0.0 | 256 | 65536 |
| /17 | 255.255.128.0 | 128 | 32768 |
| /18 | 255.255.192.0 | 64 | 16384 |
| /19 | 255.255.224.0 | 32 | 8192 |
| /20 | 255.255.240.0 | 16 | 4096 |
| /21 | 255.255.248.0 | 8 | 2048 |
| /22 | 255.255.252.0 | 4 | 1024 |
| /23 | 255.255.254.0 | 2 | 512 |

Role of subnet mask

A Subnet mask is to logically divide networks into smaller, more manageable and efficient segments, improving network performance. 

Simple subnetting
Reserved "private" IP addresses

Private IP addresses are reserved for use within local, private networks and are not routable on the public internet

Using ping to test connectivity

Simple troubleshooting of interconnected LANs

### The Bottom-Up Troubleshooting Approach

The bottom-up troubleshooting approach also uses the OSI model as its guiding principle with the physical layer (bottom layer of the OSI seven-layer network model) as the starting point. In this approach, you work your way layer by layer up toward the application layer and verify that relevant network elements are operating correctly. You try to eliminate more and more potential problem causes so that you can narrow down the scope of the potential problems.

**he spot-the-differences approach:** As the name implies, this approach compares network devices or processes that are operating correctly to devices or processes that are not operating as expected and gathers clues by spotting significant differences

### The Top-Down Troubleshooting Approach

The top-down troubleshooting method uses the OSI model as a guiding principle. One of the most important characteristics of the OSI model is that each layer depends on the underlying layers for its operation. This implies that if you find a layer to be operational, you can safely assume that all underlying layers are fully operational as well.

### The Follow-the-Path Troubleshooting Approach

The follow-the-path approach is one of the most basic troubleshooting techniques, and it usually complements one of the other troubleshooting methods such as the top-down or the bottom-up approach.

### The Divide-and-Conquer Troubleshooting Approach

The divide-and-conquer troubleshooting approach strikes a balance between the top-down and bottom-up troubleshooting approaches. If it is not clear which of the top-down or bottom-up approaches will be more effective for a particular problem

Configure Static Routing

Need/Benefit of Routing Protocols

**efficient and reliable data transmission in computer networks** by determining the best paths for data packets to travel
Scalability and Flexibility:

IGP vs. EGP Routing Protocols

IGP: a type of routing protocol used within a single network (or autonomous system) to exchange routing information between routers IS-IS

EGPs: are used to exchange routing information between different autonomous systems, like between different ISPs. BGP

Configuring RIP

```
R1(config)#router rip
R1(config-router)#network 192.168.12.0
R1(config-router)#network 172.16.1.0
```

Routing Information Protocol (RIP) is an interior gateway protocol (IGP) created for use in small,
homogeneous networks. It is a distance-vector routing protocol that uses broadcast User Datagram Protocol
(UDP) data packets to exchange routing information. The protocol is documented in RFC 1058. You can find
detailed information about RIP

Benefits and Purpose of VLANs

establish the logical connection of computers, servers, and other network devices into a virtual LAN despite their physical location. Network Segmentation and reduced cost. Increased segmentation protecting device communication

Simple VLAN configuration

VLAN name

VLAN state

Shutdown or not shutdown

hen you delete a specified VLAN, the ports associated to that VLAN become inactive and no traffic flows. When you delete a specified VLAN from a trunk port, only that VLAN is shut down and traffic continues to flow on all the other VLANs through the trunk port.

However, the system retains all the VLAN-to-port mapping for that VLAN, and when you reenable or re-create, that specified VLAN, the system automatically reinstates all the original ports to that VLAN. The static MAC addresses and aging time for that VLAN are not restored when the VLAN is reenabled.

Any switch port can belong to a VLAN, and unicast, broadcast, and multicast packets are forwarded and flooded only to end stations in that VLAN. Each VLAN is considered as a logical network, and packets destined for stations that do not belong to the VLAN must be forwarded through a router. The following figure shows VLANs as logical networks. The stations in the engineering department are assigned to one VLAN, the stations in the marketing department are assigned to another VLAN, and the stations in the accounting department are assigned to another VLAN.

Wireless Network terms (SSID, Access Point, Channel, WPA2...)
CIA Foundations for Network Security
Troubleshooting Methodology and 6 Troubleshooting Approaches (If covered in your section)

Define the Problem

Establish a Theory of Probable Cause

Test the Theory to Determine the Cause

Establish a Plan of Action and Implement the Solution

Verify Full System Functionality and Implement Preventive Measures

Document Findings