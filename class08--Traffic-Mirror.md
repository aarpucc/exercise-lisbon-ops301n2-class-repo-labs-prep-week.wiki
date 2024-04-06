## Computer Network - frame work AAA (Authentication, Authorization and Accounting) provides extra level of security
### Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
* Authentication is the process in which it is identified whether the user who wants to access network resources is valid or not, for this it requests the username and password, administrators can use various methods, including the use of the local database of that device or request an external server.
* Authorization provides the capabilities that are enforced by policies for the user after gains access to the network, as well after authentication of the authorization provided to the user determines which resources user has access to and can perform.
* It provides means of monitoring and capturing the events done by the user while accessing the network resources. It even monitors how long the user has access to the network.(source geeksforgeeks.org)
### What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
The administrator should mention the local database of the device as a backup, in the method list to implement AAA.
### What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
[diagram of NAS using ACS server](https://app.diagrams.net/?src=about#Aaarpucc%2Flabclass05%2Fmain%2Fnull%2FUntitled%20Diagram.drawio#%7B%22pageId%22%3A%22RHWuExBthj_on4bjZEoH%22%7D)
## RADIUS (Remote Authentication Dial-In User Service) Concepts 
### What are the benefits of using RADIUS for authentication and authorization?
Having a central database provides better security, because it enables to  maintain user profiles in a central database that all remote servers can share, allows and support large numbers of users connecting remotely to internet service providers (ISPs) or corporate networks via modem pools.
### What is RADIUS and what does it stand for?
It is a client-server protocol and software that enables remote access servers to communicate with a central server to authenticate and authorize their access to the request system or service.
### Research: What encryption algorithms does RADIUS use?
The encryption algorithms used in RADIUS is done through the use of several protocols such as:
* Transport Layer Security (TLS): TLS provides encryption and authentication for data transmitted over a network. When RADIUS operates over TCP (Transport Control Protocol) or SCTP (Stream Control Transmission Protocol), TLS can be used to secure the communication between RADIUS clients and servers.
* IPsec (Internet Protocol Security): IPsec can be used to secure the communication between RADIUS clients and servers by encrypting the IP packets at the network layer. It provides data confidentiality, integrity, and authentication.
* EAP (Extensible Authentication Protocol): EAP is often used within RADIUS for authentication. Depending on the EAP method being used, different encryption mechanisms can be employed. For example:
EAP-TLS (EAP Transport Layer Security) uses TLS for encryption and EAP-PEAP (Protected Extensible Authentication Protocol) typically uses TLS for secure tunneling.
* MS-CHAP (Microsoft Challenge-Handshake Authentication Protocol): While not recommended due to known vulnerabilities, MS-CHAP is still used in some environments. MS-CHAP v2 includes mutual authentication and encryption using the Microsoft Point-to-Point Encryption (MPPE) protocol, which employs RC4 stream cipher.

***
(gpt source)
