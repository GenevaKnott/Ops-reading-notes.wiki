## Readings: Network Connection

 Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.

### Reading SSH Protocol
[SSH Protocol-Secure Remote Login](https://www.ssh.com/academy/ssh/protocol)
1. What is the Secure Shell (SSH) Protocol?

+ SSH is a method for secure remote login from one computer to another. SSH provides alternative options for strong authentication, and protects communications security through encryption.
+ Secure Shell (SSH) Protocol (port 22) is a secure remote login protocol
+ PuTTy - commonly used GUI for establishing an SSH connection

2. What are the typical uses of the SSH protocol?

+  In corporate networks SSH Protocol is used for:

+     providing secure access for users and automated processes


+     interactive and automated file transfers

+     issuing remote commands

+     managing network infrastructure and other mission-critical system components.

3. How does the SSH protocol work?

+ It works in a client server model when the SSH client connects to the SSH Server to establish the connection

![SSSH Protocol.png]() 

4. How is the data kept safe when transmitted between the SSH client and server?

+ The SSH client drives the connection setup process and uses public key cryptography to verify the identity
+ strong symmetric encryption and hashing algorithms ensure privacy and integrity


5. What is SFTP?

+ SFTP is secure file transfer protocol used to secure file transfer.
+ Most widely used secure file transfer protocol that runs over SSH
+ Replaced the far less secure FTP (plaint text) and is replacing the less secure FTP/S
+ Easier to configure, protects against password sniffing and MiTM attacks
+ Encrypts data and authenticates server and user
+ SCP Command - file transfer program for SFTP in Linux
++ scp [-r] file ... [user@]host:[path]
+ Copies one or more files to host


[ What is RDP? And How to Use it](https://www.comparitech.com/net-admin/what-is-rdp/)

1. What is RDP? And how to use it

+ RDP stands for Remote Desktop Procedure and allows remote users to see and use Windows on a device in another location. Key peripherals allow you to use the device as if you were in front of it. 
+ In order to make it work you need two components and RDP server and RDP client.

2. What is Windows Remote Desktop Connection?

+ The Windows RDP is a tool that gives users the ability to connect to a remote Windows PC or server over internet or on local networks. It gives full access to tools and software installed on the device. Windows PC and servers can use RDP to connect to Windows devices, however only certain versions of Windows allow RDP connections.


3. What is the RDP port number?

+port 3389 which is a well known port and regularly scanned to be exploited. You must take precautions to secure it.

## **Things I want to know more about**

I wanted to know why Windows versions do not all allow RDP connections. 


### **Works Cited**

Tatu Ylonen: SSH - Secure Login Connections over the Internet. Proceedings of the 6th USENIX Security Symposium, pp. 37-42, USENIX, 1996.
