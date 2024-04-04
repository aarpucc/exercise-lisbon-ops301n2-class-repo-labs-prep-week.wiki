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
## How can network traffic mirroring be used for network security?
## Are there any legal or ethical considerations when using network traffic mirroring?
