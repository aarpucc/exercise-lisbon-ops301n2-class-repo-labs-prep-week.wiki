### What is the main purpose for implementing NAT on a network?
The main purpose it is because allows several devices to access the internet through a single public address, this procedure is achieved by translating private IPs to public addresses, in this process one or more private addresses can be translated into public addresses and vice versa, in addition to this, it can mask ports, that is, it translates the host's port number with another port number in the packet that will be routed to the destination, making the corresponding entries of the ip and port number in the nat 
table. There are 3 types of configurations: 
* static Nat 
* dynamic Nat 
* Port address translation is the most used because it allows several private IPs to be translated into a single public IP, using port numbers to distinguish traffic.
### At what layer of the OSI model does NAT happen?
NAT works at layer 3 because it is modify the IP header, but if you use PAT you could say that it is working at layer 4 as well because it might change the source port of the packet,(source:skillset).
### What happens to packets when NAT runs out of addresses in the pool of available IP's?
If NAT runs ouf of ip's will drop the package. 
### What disadvantage does using NAT pose for routers?
The translation results in switching path delays, complicates tunnel protocols, and despite being a network layer device, it interferes with the transport layer because it uses the number of ports.


