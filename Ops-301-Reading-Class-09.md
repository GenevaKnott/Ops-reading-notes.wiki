# Readings: Traffic Mirroring

[How to capture network traffic? SPAN vs TAP](https://accedian.com/blog/capture-network-traffic-span-vs-tap/)

1. What are the differences between SPAN and TAP?

    Port mirroring is referred to as SPAN or roving analysis, while TAP is Terminal access point.

    SPAN is a method of monitoring network traffic which forwards a copy of each incoming and/or outgoing packet from one (or several) port(s) (or VLAN) of a switch to another port where the analysis device is connected.

     + an administrator selects one or several ports from which all packets will be copied (source ports) and another port or ports where the copies of the packets will be sent (destination port)
    

    TAP is a hardware device which can passively capture traffic on a network and used to monitor the traffic between two points in the network.

    +  at least three ports: an A port, a B port, and a monitor port


2. What types of network devices can support network traffic mirroring?

Switches, some routers passive TAP or an Ethernet repeater (”hub”)

3. How can network traffic mirroring be used for network security?

    TAPs can be used in security applications and are non-obtrusive, not detectable on the network, can deal with full-duplex and non-shared networks, and will usually pass-through traffic even if the tap stops working or loses power.

4. Are there any legal or ethical considerations when using network traffic mirroring?

    Data privacy laws and regulations that govern the monitoring and interception of network traffic should be reviewed. Do you have the appropriate authorization from the organization to TAP or port mirror or is this a hacker. Network traffic mirroring can potentially capture sensitive information such as passwords, credit card numbers, and personal data. Traffic could be confidential or require levels of security to even have access to the information/data being sent.



### I watched the following Videos:

[Logs and Monitoring](https://www.professormesser.com/network-plus/n10-008/n10-008-video/logs-and-monitoring-n10-008/#) 