This lab was about ARP observations. Address Resolution Protocol (ARP), broadcasts are used to send out a request packet to all devices on a local network, asking which device owns a specific IP address, and to find out the MAC address of each device mostly in a singular network.

I will need to know commands such as ip -s -s neigh flush all flushes the ip address on your device for a new one.
Operating Systems use ARP Cache to store the MAC address of recently resolved IP addresses and flushing means finding new ones fro it.

I still have trouble understanding ARP entirely as the switch only has the addresses of devices it is connected to.

Make sure to document among other things, how to dump your arp cache in linux (see videos from module 2) in linux.  Make sure to reflect on this exercise as well.

To dump your ARP cache in Linux, use the command "ip neigh show" in your terminal to show them -s -s -neigh flush all as it stores possible mac addresses at an ip address best for static ip addresses.