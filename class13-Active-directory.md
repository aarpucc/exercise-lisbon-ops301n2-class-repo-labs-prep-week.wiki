### What exactly is “Active Directory” and are the key services it provides?
Active directory works specifically in the window domain network environment, it serves as a base as an administrator, so it increases security because it allows centralized management to control who can access your network infrastructure, such as users, computers, printers and software in addition to providing services for this management. 
* Authentication: Active Directory authenticates and validates the identity of users and computers within a network, to grant access to resources based on their permissions.
* Authorization: Define security policies and permissions for users and groups so administrators can assign specific permissions to individual users or groups to control their access to files, folders, and other network resources.
* Centralized Management: Administrators can use users Computers to create, modify, and delete user accounts, groups, and organizational units (OUs) that exist on domain.
* Group Policy: Allows administrators to define configurations and security settings for users and computers across the network, that includes desktop settings, security options, software installation.
* Directory Services: Stores information about network resources in a database called the Active Directory database. This database have information about, users, groups, computers, and printers, and allow managing these resources.
* DNS (Domain Name System) Integration: Store information about domain resources, like domain controllers, computers, and services, and facilitate the resolution of domain names to IP addresses.
* Replication: synchronize directory information between domain controllers. This ensures that changes made to directory objects on one domain controller are replicated to other domain controllers, maintaining consistency and redundancy across the network.
* Security: There are some features, including authentication protocols (e.g., Kerberos), encryption, auditing capabilities, and account policies to help protect network resources from unauthorized access and security threats. 
### What are the differences between a domain, forest, and tree in Active Directory?
* A domain is the administrative unit in AD (active directory), it has its own name, which is unique and contains all objects (e.g. pc, users) that belong to this domain, they share the existing data of a common login and can access resources based on the existing permissions for each one, assigned by the administrator.
* A tree is a set of domains that share a similar domain name and are connected based on hierarchical levels, in other words, as if it were a tree where the root domain is at the top and the other domains branch out below it. All domains share the same AD schema and have a central repository with information on all objects in the tree.
*example:
Forest: Imagine a large national park with several distinct ecosystems (trees).
Tree: Each ecosystem (tree) represents a domain tree with its own set of species (domains) sharing a common environment.
Domain: Each domain is like a specific habitat within the ecosystem, with its own unique population (users and computers).
example source gemini
### How can objects (e.g. users, devices) within a domain be grouped?
There are many group objects (users, devices) in an AD (active directory) domain:
* Security groups control and manage access, users or devices assigned to a group have the same permissions as that group, so administrators more efficiently grant or withdraw access to a set of resources by a group of users or devices .
* Distribution groups contain a list of email addresses, this situation speeds up communication because it sends emails to a defined set of recipients.
* Organizational Units (OUs) provide a way to logically organize objects within a domain, helping to more efficiently manage a greater number of objects (users, computers, etc.)
* Active Directory Attributes: Objects in Active Directory have several attributes associated with them, such as department, location, or job title. It can be used to manage groups of objects that have the same specific characteristics.
### Explain the benefits of Active Directory, as you would to a family member.
Active directory it is extremely functional because keep everything organized, safe, and running smoothly in our computer network, so Some benefits are:
* the ability to Keep Everything Organized.
* Easy Access Control it is the capacity to gives us digital keys to control who can access what on our network.
* Saves Time and Effort allow instead of manually changing settings or permissions for each computer or user, Active Directory allow us to change things all at once from one place.
* Security Guard for our Network it helps us set up strong passwords, and detect any suspicious activity.
