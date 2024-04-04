## What are the differences between SPAN and TAP?
### SPAN (port mirroring) 
monitors network traffic and forwards a copy of each packet that enters or leaves one or more ports of a switch to another port where the device that performs the analysis is connected, this can be done locally or remotely .
### benefits:
* low cost
* can be configured remotely via IP
* is the only way to capture intra switch traffic
* can capture traffic on multiple ports at the same time
### disadvantages:
* filters physical errors
* has an impact on the cpu of the switches
### TAP (terminal access point) 
is a hardware device that passively captures traffic from a network. It normally has 3 ports, two to connect points A and B, and a monitor port where the copied traffic goes, so that an analysis device can see it. They are typically used in security applications because they are non-intrusive and are not detectable on the network.
### Benefits:
* do not lose packages
* monitor all packets including MAC hardware and media errors.
* there is full visibility even in congested situations
### disadvantages:
* is expensive
* no visibility of intra-switch traffic
## What types of network devices can support network traffic mirroring?
### Switches:
Managed switches often support port mirroring functionality, allowing you to mirror traffic from one or more ports to another designated port.
### Routers: 
Some advanced routers offer port mirroring capabilities, although this feature may not be as common as in switches.
### Firewalls:
Next-generation firewalls and other advanced firewall devices may support traffic mirroring for monitoring and analysis purposes.
### TAPs (Test Access Points): 
These are specialized devices that are specifically designed for network traffic monitoring and analysis. They can passively monitor and forward network traffic to analysis tools without introducing latency or affecting network performance.
### Network Monitoring Tools and Appliances:
Dedicated network monitoring appliances or software applications often have the ability to capture and analyze network traffic. They may leverage port mirroring functionality on switches or other network devices to capture the necessary traffic.
### Network Load Balancers:
Some advanced load balancers may support traffic mirroring for monitoring the health and performance of servers behind the load balancer.
### Network Intrusion Detection/Prevention Systems (IDS/IPS): IDS/IPS devices may utilize port mirroring to monitor network traffic for suspicious patterns or activities.
        *source chatgpt
## How can network traffic mirroring be used for network security?
Allows you to monitor traffic crossing networks and identify possible cyber attacks in critical workplaces, for example web servers or databases, earlier.
## Are there any legal or ethical considerations when using network traffic mirroring?
Yes, there are laws designed to protect privacy online. They apply to both private entities and governments. Laws follow a basic pattern. Fundamentally, certain types of network monitoring and data access are prohibited, meaning people who violate prohibitions imposed by third-party content can be sued by the people whose privacy they invade.
