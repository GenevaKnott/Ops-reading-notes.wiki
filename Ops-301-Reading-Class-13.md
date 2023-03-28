### Reading Active Directory

[What is Active Directory?](https://www.cyberark.com/what-is/active-directory/)


1. What exactly is “Active Directory” and are the key services it provides?

Active Directory (AD) is Microsoft’s directory and identity management service for Windows domain networks.

Some key services include: 

+ Active Directory Domain Services (AD DS) – the core Active Directory service used to manage users and resources.

+ Active Directory Lightweight Directory Services (AD LDS) – a low-overhead version of AD DS for directory-enabled applications.

+ Active Directory Certificate Services (AD CS) – for issuing and managing digital security certificates.

+ Active Directory Federation Services (AD FS) – for sharing identity and access management information across organizations and enterprises.

+ Active Directory Rights Management Services (AD RMS) – for information rights management (controlling access permissions to 
documents, workbooks, presentations, etc.)

2. What are the differences between a domain, forest, and tree in Active Directory?

Domain: A domain is the basic unit of organization in Active Directory. It defines a security boundary for objects such as users, computers, and groups. A domain can span multiple physical locations, but all objects within a domain share a common security policy and database.

Forest: A forest is a collection of one or more domains that share a common schema, configuration, and global catalog. A forest represents a complete Active Directory environment and is identified by a unique name. Each forest has its own security boundary and can contain multiple domains.

Tree: A tree is a collection of one or more domains that share a contiguous namespace. A tree is formed when a new domain is created as a child of an existing domain. The child domain shares a common namespace with the parent domain, and together they form a tree.


3. How can objects (e.g. users, devices) within a domain be grouped?

Objects within a domain in Active Directory can be grouped using containers and organizational units (OUs). Both containers and OUs provide a way to organize and manage objects in a hierarchical structure.

Containers: A container is a type of object that can be used to group other objects in a domain. Containers are similar to folders in a file system, and they can be nested to create a hierarchical structure. However, containers cannot have group policies applied to them, and they cannot be used to delegate administrative control.

Organizational Units (OUs): An OU is a type of object that can be used to group other objects in a domain. OUs are similar to containers, but they have additional features, such as the ability to delegate administrative control and apply group policies. OUs can also be nested to create a hierarchical structure.

4. Explain the benefits of Active Directory, as you would to a family member.

Active directory is a fancy phone book that allows you to store information about people and computers on a network like names, passwords, and permissions. 


## I Watched these Videos:

[DHCP Overview](https://www.professormesser.com/network-plus/n10-008/n10-008-video/dhcp-overview-n10-008/)

[Configuring DHCP](https://www.professormesser.com/network-plus/n10-008/n10-008-video/configuring-dhcp-n10-008/)
