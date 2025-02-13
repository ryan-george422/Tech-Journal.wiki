# LAN Devices-Switches

Most modern LANs use a “switched star” topology

## Switch Lookup Tables

Switches store MAC address and port information in a table

- Different names for tables
    - CNAM

## How do switches use build tables

Learn addresses by watching packets

acts like a hub until built

When switches don’t know a MAC it will flood out

# Hubs vs Switches

- Ethernet hubs
    - Layer 1 device examine only the bits
    - whatever comes in one comes out the others

They ask with ARP which is the Addressing Resolution Protocol

# MAC Addresses and ARP

How do we know Comp C’s 

NIC’s will only pickup MAC addresses it knows so it has to go through a router or switch which knows what it is.

Other computers do not respond to the request.

Next NIC is always default gateway from beginning. Layer 2 is always re-written as it crosses each router.