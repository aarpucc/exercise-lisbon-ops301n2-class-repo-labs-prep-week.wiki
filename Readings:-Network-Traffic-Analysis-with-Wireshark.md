Bruno Fernandes 13.03.2024

Layers of OSI Model
What does “OSI” stand for?
OSI or open system interconnection, is the process of transmitting data between computers. It is divided into 7 seven layers.
List the 7 layers of the OSI model and what each one is responsible for.
The seven layers are:

Physical Layer
It is responsible for connection between devices. The information is in the form of bits, send the signal to the Data link layer in the shape of 0s and 1s.
Data Link Layer
The main function is to make sure data transfer is error-free from one node to another, over the physical layer, and provides the logic for the data link as it controls the synchronization, multiplexing, and flow control. When a package arrives in a network it is the responsibility of the Data Link Layer to transmit it to the host using its MAC address.
DTL is divided in two layers:
Logical Link Control (LLC) it controls the synchronization, multiplexing, flow control, and error checking functions
Media Access Control (MAC) is the identification number for the hardware.

Network Layer
Transmits data from one host to another located in different networks, also selects the sorter path to transmit the packet. The sender and receiver’s IP addresses are placed in the header, through layer protocols.
Transport Layer
This layer provides services to the network layer and application layer. The data is named by Segments. It is responsible for end-to-end delivery of complete messages, and re-transmits the data if it detects an error. Transport layer header includes an address called port address, that makes sure that the message is delivered to the correct process.Transport layer is operated by the Operating System, and communicates with the Application Layer by making system calls.
Device or Protocol used on this layer TCP, UDP NetBIOS, PPTP.  

Session Layer
Establishes connection, maintenance of sessions, authentication and also ensures security.

Presentation Layer
The data from the application is extracted and manipulated in the format that is required by the network. Also reduces the number of bits that need to be transmitted on the network. 
Application Layer
That’s where the applications create data, which will be transferred over the network, and also display the received information to the user.
Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?
The hardware layers are Physical Layer, Data Link Layer and Network Layer, hardware layer means that the communication between the layers is made by physical materials (ex. cables), electric impulses and binary language. Software layers are Transport Layer, Session Layer, Presentation Layer and Application Layer, starting on transport layer because it is the first layer that is operated by an operating system and is the first application which gives possibility to an user to interact with a system.
How can the OSI model be used in troubleshooting?
OSI model can help because it divides the network into 7 layers. It is easier to understand where the issue is, because it is standard, i.s. Each layer has fixed functions and protocols, also allows improvements and updates separately.

What Is Wireshark and How Is It Used?
What is Wireshark?
Is a tool that allows capturing network packages that professionals can use for real time or offline analysis. 

What is a packet?
It is a unit of data in a typical Ethernet network.
What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?
	The three high level things does Wireshark accomplish are:
Packet capture: wireshark in real time grabs streams thousands of packets at time.
Filtering: Wireshark splits random data in real time using filters. This allows us to obtain only the information we need.
Visualization: Wireshark allows you to view entire conversations and network flows.
	We can use wireshark to nefarious purposes by corrupting, manipulating and destroying data, gaining access to confidential information and causing damage to various organizations, we also can use to benevolent purposes like helping to analyze any changes in the transmission and flow of data and packets on networks in order to prevent any loss of information or attacks.


Things I want to know more about
how to manipulate packages
learn the commands of wireshark

***
