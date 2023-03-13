[What is Wiresharka and How is it Used](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)

### Wireshark is a network protocol analyzer, or an application that captures packets from a network connection. 

+  help you capture network packets and display them at a granular level

+ lets you put your network traffic under a microscope, and then filter and drill down into it, zooming in on the root cause of problems, assisting with network analysis and ultimately network security.

+ Wireshark is a packet sniffer and does three things:
    + Packet Capture: listens to a network connection in real time and then grabs entire streams of traffic 

    + Filtering: capable of slicing and dicing all of this random live data using filters. applying a filter can obtain just the information needed

    + Visualization: Allows you to dive right into the very middle of a network packet. Allows you to visualize entire conversations and network streams.

+ Has many uses like troubleshooting, often used to trace connections, view the contents of suspect network transactions and identify bursts of network traffic

+ can use as a tool to understand network traffic analysis, how communication takes place when particular protocols are involved and where it goes wrong when certain issues occur.

+ can only sniff traffic between your local computer and the remote system it is talking to
+ **can’t** help with decryption with regards to encrypted traffic.

+ **can’t** really tell you if a particular IP address it finds in a captured packet is a real one or not

+ You can download Wireshark for free at www.wireshark.org. It’s also freely available, as an open source application under the GNU General Public License version 2.


### **Color in Wireshark         Packet Type**

Light purple-        TCP

Light blue -         UDP

Black-             Packets with errors

Light green-         HTTP traffic

Light yellow-       Windows-specific traffic, including Server Message   (SMB)and NetBIOS

Dark yellow-        Routing

Dark gray-          TCP SYN, FIN and ACK traffic


[Layers of OSI](https://www.geeksforgeeks.org/layeYou can download Wireshark for free at www.wireshark.org. It’s also freely available, as an open source application under the GNU General Public License version 2.rs-of-osi-model/)

+ OSI stands for Open Systems Interconnection

+ It is a 7 layer architecture with each layer having specific functionality to perform. The 7 layers work collaboratively to transmit the data.

1. Physical Layer (Layer 1) :
    + lowest level
    + responsible for the actual physical connection between the devices
    + contains information in the form of bits

+ The functions of the physical layer are as follows:  

    + Bit synchronization: The physical layer provides the synchronization of the bits by providing a clock. This clock controls both sender and receiver thus providing synchronization at bit level.

    + Bit rate control: The Physical layer also defines the transmission rate i.e. the number of bits sent per second.

    + Physical topologies: Physical layer specifies the way in which the different, devices/nodes are arranged in a network i.e. bus, star, or mesh topology.

    + Transmission mode: Physical layer also defines the way in which the data flows between the two connected devices. The various transmission modes possible are Simplex, half-duplex and full-duplex.

2. Data Link Layer (DLL) (Layer 2) :

+ responsible for the node-to-node delivery of the message
+ make sure data transfer is error-free from one node to another, over the physical layer
+ Data Link Layers has two sublayers
    + Logical Link Control (LLC)
    + Media Access Control (MAC)

+ DLL also encapsulates Sender and Receiver’s MAC address in the header

The functions of the Data Link layer are :  

+ Framing: Framing is a function of the data link layer. It provides a way for a sender to transmit a set of bits that are meaningful to the receiver. This can be accomplished by attaching special bit patterns to the beginning and end of the frame.

+ Physical addressing: After creating frames, the Data link layer adds physical addresses (MAC address) of the sender and/or receiver in the header of each frame.

+ Error control: Data link layer provides the mechanism of error control in which it detects and retransmits damaged or lost frames.

+ Flow Control: The data rate must be constant on both sides else the data may get corrupted thus, flow control coordinates the amount of data that can be sent before receiving acknowledgement.

+ Access control: When a single communication channel is shared by multiple devices, the MAC sub-layer of the data link layer helps to determine which device has control over the channel at a given time.


3. Network Layer (Layer 3) :

+ works for the transmission of data from one host to the other located in different networks

selects the packet routing i.e. selection of the shortest path to transmit the packet, from the number of routes available

The fucntions of the Network Layer are:

+ Routing: The network layer protocols determine which route is suitable from source to destination. This function of the network layer is known as routing.

+ Logical Addressing: In order to identify each device on internetwork uniquely, the network layer defines an addressing scheme. The sender & receiver’s IP addresses are placed in the header by the network layer. Such an address distinguishes each device uniquely and universally.

4. Transport Layer (Layer 4) :
+  provides services to the application layer and takes services from the network layer

+ referred to as Segments

+ responsible for the End to End Delivery of the complete message

The functions of the transport layer are as follows:  

+ Segmentation and Reassembly: This layer accepts the message from the (session) layer, and breaks the message into smaller units. Each of the segments produced has a header associated with it. The transport layer at the destination station reassembles the message.

+ Service Point Addressing: In order to deliver the message to the correct process, the transport layer header includes a type of address called service point address or port address. Thus by specifying this address, the transport layer makes sure that the message is delivered to the correct process.


The services provided by the transport layer :  

+ A. Connection-Oriented Service: It is a three-phase process that includes 

    + – Connection Establishment 
    + – Data Transfer 
    + – Termination / disconnection 

The receiving device sends an acknowledgement, back to the source after a packet or group of packets is received. 

+ B. Connectionless service: It is a one-phase process and includes Data Transfer. 
    +  Receiver does not acknowledge receipt of a packet. 

5. Session Layer (Layer 5) :

The functions of the session layer are :  

+ Session establishment, maintenance, and termination: The layer allows the two processes to establish, use and terminate a connection.

+ Synchronization: This layer allows a process to add checkpoints which are considered synchronization points into the data. These synchronization points help to identify the error so that the data is re-synchronized properly, and ends of the messages are not cut prematurely and data loss is avoided.

+ Dialog Controller: The session layer allows two systems to start communication with each other in half-duplex or full-duplex.

6. Presentation Layer (Layer 6):

The functions of the presentation layer are : 

+   Translation: For example, ASCII to EBCDIC.

+   Encryption/ Decryption: Data encryption translates the data into another form or code. The encrypted data is known as the ciphertext and the decrypted data is known as plain text. A key value is used for encrypting as well as decrypting data.

+   Compression: Reduces the number of bits that need to be transmitted on the network.

7. Application Layer (Layer 7)

+ produce the data

The functions of the Application layer are :  

 1. Network Virtual Terminal
 2. FTAM-File transfer access and management
 3. Mail Services
 4. Directory Services

( ALl infromation was retrived from listed website https://www.geeksforgeeks.org/layers-of-osi-model/)

I watched these videos:

[Understanding the OSI model](https://www.professormesser.com/network-plus/n10-008/n10-008-video/understanding-the-osi-model-3/)

[Data Communication](https://www.professormesser.com/network-plus/n10-008/n10-008-video/data-communication/)

[Packet,Routers,Reliability](https://www.youtube.com/watch?v=aD_yi5VjF78)