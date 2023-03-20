# Reading: Network Address Translation

[Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

### Network Address Translation (NAT) is a process in which one or more local IP address is translated into one or more Global IP address and vice versa in order to provide Internet access to the local hosts. It does the translation of port numbers i.e. masks the port number of the host with another port number, in the packet that will be routed to the destination. It then makes the corresponding entries of IP address and port number in the NAT table. NAT generally operates on a router or firewall.



1. What is the main purpose for implementing NAT on a network?

    NAT is to allow multiple devices to access the Internet through a single public address. 

2. At what layer of the OSI model does NAT happen?

    Layer 3 in the Network layer the Network Address Translation (NAT) is a process in which one or more local IP address is translated into one or more Global IP address and vice versa in order to provide Internet access to the local hosts
3. What happens to packets when NAT runs out of addresses in the pool of available IPs?

    If NAT runs out of addresses, no address is left in the pool configured then the packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent.

4. What disadvantage does using NAT pose for routers?

    Translation results in switching path delays. Certain applications will not function while NAT is enabled. 
    Complicates tunneling protocols such as IPsec. The router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 

# I watched these videos:

[Network Address Translation](https://www.professormesser.com/network-plus/n10-007/network-address-translation-3/)

[Common Network Types](https://www.professormesser.com/network-plus/n10-007/common-network-types/)

[IPv4 and IPv6 Addressing](https://www.professormesser.com/network-plus/n10-007/ipv4-and-ipv6-addressing/)