# Readings: RADIUS Authentication

[Computer Network - AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.

+ Authentication: Allows an administrator to choose how they verify the identity of a user or device. This process can be done by use of a username and password, biometric authentication, or digital certificates. 

Think of this like your having a party at your house and you invited only a handful of friends, so only these friends have your address, the time and date. Now when these friends show up, should only be the ones you gave the information to and authorized them to come over for the party. The last one is accounting so now all your friends have shown up at the door and you see them enter and you can account for who attended the party and what they do once they enter your home or controlled area. You determine when they leave and how many come in and what they get access to. 

+ Authorization: Determines what resources or actions a user or device can access or perform once authenticated. Administrators can do this by defining permissions and access control lists. 

+ Accounting: This involves keeping track of the actions of users or devices on the network like logging user activity, tracking resource usage, and monitoring network traffic. This can help identify security breaches, troubleshoot network problems, and optimize network performance



2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?

 If the ACS server fails to authenticate, the administrator should mention using the local database of the device as a backup, in the method list, to implement AAA.


3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.

   The client or Network Access Server (NAS) sends authentication requests to the ACS server and the server takes the decision to allow the user to access the network resource or not according to the credentials provided by the user. 
  

[RADIUS Concepts](https://wiki.freeradius.org/guide/Concepts)

1. What are the benefits of using RADIUS for authentication and authorization?

    RADIUS allows for centralized management of user authentication and authorization, reducing the need for individual device-level authentication and streamlining the management process. RADIUS uses strong encryption and hashing algorithms to protect sensitive user data, preventing unauthorized access and reducing the risk of security breaches. RADIUS can handle large numbers of authentication requests, making it ideal for use in large organizations or service provider networks. RADIUS provides accounting features that enable organizations to track network resource usage, generate usage reports, and bill users for their usage.

2. What is RADIUS and what does it stand for?

    Remote Authentication Dial In User Service (RADIUS) and the official port number is 1812. It is a networking protocol that provides centralized authentication, authorization, and accounting (AAA) management for users who connect and use network resources.

3. Research: What encryption algorithms does RADIUS use?    

Based on research I found this:

    Message Digest 5 (MD5): MD5 is a widely used cryptographic hash function that generates a 128-bit hash value. It is used in RADIUS to provide integrity and authentication for messages exchanged between the RADIUS client and server.

    Secure Hash Algorithm (SHA): SHA is a family of cryptographic hash functions designed by the National Security Agency (NSA) that generate hash values with lengths of 224, 256, 384, or 512 bits. SHA is used in RADIUS to provide message integrity and authentication.

    Password Authentication Protocol (PAP): PAP is a simple authentication protocol that sends user credentials in clear text. It is used in RADIUS to authenticate clients, but it is not considered secure because passwords are sent in clear text.

    Challenge-Handshake Authentication Protocol (CHAP): CHAP is a more secure authentication protocol that uses a challenge-response mechanism to authenticate clients. It is used in RADIUS to provide stronger authentication than PAP.

    Extensible Authentication Protocol (EAP): EAP is a flexible authentication framework that supports a variety of authentication methods, including smart cards, digital certificates, and biometrics. EAP is used in RADIUS to provide more robust authentication options than PAP or CHAP.




### I watched these videos:

[Authentication Methods](https://www.professormesser.com/network-plus/n10-008/n10-008-video/authentication-methods-n10-008/)

[Defense in Depth](https://www.professormesser.com/network-plus/n10-008/n10-008-video/defense-in-depth-n10-008/)

[RADIUS and TACACS](https://www.professormesser.com/security-plus/sy0-401/radius-and-tacacs-2/)

[Kerberos](https://www.professormesser.com/security-plus/sy0-401/kerberos-2/)