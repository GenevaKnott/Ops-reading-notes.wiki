[What is a Port Scanner and How does it Work?](https://www.varonis.com/blog/port-scanning-techniques)


A port scanner is a computer program that checks network ports for one of three possible statuses – open, closed, or filtered.

 + port scanner sends a network request to connect to a specific TCP or UDP port on a computer and records the response

 + helps network engineers diagnose network issues or application connectivity issues, or helps attackers find possible ports to use for infiltration into your network

1. **What is a port?**

    A port is a virtual location where networking communication starts and ends. There are two kinds of network ports TCP and UDP. The first 1023 TCP ports are reserved for applications like **FTP(21), HTTP(80), or SSH(22)** and the Internet Assigned Numbers Authority (IANA) reserves these points to keep them standardized. TCP ports 1024 – 49151 are available for use by services or applications.

2. **What does a port scanner send to a port to check the current status?**

    A port scanner sends a TCP or UDP network packet and asks the port about their current status. (Open, Accepted/ Closed, Not listening/ Filetered, Dropped, Blocked)


3. **When a port scanner sends a request to connect, what are the three possible responses? Describe them.**

   The three types of responses are below:

    **Open, Accepted:** The computer responds and asks if there is anything it can do for you.

    **Closed, Not Listening:** The computer responds that “This port is currently in use and unavailable at this time.”
    
    **Filtered, Dropped, Blocked:** The computer doesn’t even bother to respond. 

4. **What is the difference between TCP and UDP?**

    Transmission Control Protocol (TCP) is a nice orderly transaction protocol: TCP sends each packet in order, complete with error checking, verification, and a 3-way handshake.

    UDP doesn’t have any error checking, tends to be faster and is a connection less protocol. UDP just sends data and if a packet is missed its lost. 

[Common Ports-N10-008 Comptia Network+](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/) 

### List and describe the ports used for the following:

+ **Telnet**-a telecommunication network over TCP port 23, allows to login to devices remotely, console access.

+ **SSH**-(Secure Shell) Encrypted communication link over TCP port 22, looks and acts like Telnet

+ **DNS**- (Domain Name System) Converts names to IP addresses over UDP port 53. For large data transfer TCP will be used over port 53.

+ **SMTP**-(Simple Mail Transfer Protocol) Server to server email transfer. SMTP using plaintext is sent over TCP port 25. SMTP using TLS encryption is over TCP port 587. 

Used to send mail  from a device to a mail server. IMAP or POP3 used to recieve emails from email server.

+ **POP3**-Post office Protocol sent over TCP port 110(plaintext). POP3 over TLS over TCP port 995. Basic mail transfer.

+ **IMAP4**-(Internet Message Access Protocol v4) plaintext is sent over TCP port 143. IMAP over TLS sent over TCP port 993.

+ **HTTP**-Hypertext Transfer Protocol a web server communication used over TCP port 80.

+ **HTTPS**- HTTP over TLS or SSL and is a web server communication with encryption over TCP port 443

+ **RDP**- (Remote Desktop Protocol) remote location over TCP port 3389

+ **Ping**-Port 7 (both TCP and UDP) is used for the "echo" service.

If this service is available on a computer, UDP port 7 could be used instead of ICMP to perform a "ping".

However, most modern computers don't have the "echo" service running, so performing "ping" using UDP port 7 instead of ICMP would not work.

 ## Things I want to know more about
 Will there ever be a consolidation of ports in existence? 