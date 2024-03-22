This is an essential topic because everything is about network, so understand how networks work and we can create them and make them work, their issues and their resolution, ways to increase security or understand their weaknesses.

# Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
The network that can be used to emulate unplugged ethernet cable from the network is mode Not attached.
# Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network? 
It is NAT(network address translation) mode, this mode can access hosts in a physical LAN, NAT uses ip address 10.0.2.2 by default gateway and network mask 255.255.255.0.
# What are the three options of promiscuous mode and what does each do? 
The three modes are:
### Disabled: 
* The network interface only captures and process packets that are specifically addressed to it, this is the standard mode of normal network communication.
### Enabled: 
*  The network interface captures all the network traffic that it sees on wire, this allows the network interface analize all activity on the LAN segment. This is used for net monitoring, packet sniffing and security analysis.
### Promiscuous Mode with MAC Spoofing: 
* In this mode the network interface captures and process all traffic network on wire, but also spoof its mac address as if it is another device on network. It is useful for network penetration testing, intrusion detection and network reconnaissance. 
# What is Port Forwarding?
It is a networking technique used to redirect incoming traffic form one network port to another.

## Things I want to know more about:
* I want to know how we do physically, with cables and machines.

