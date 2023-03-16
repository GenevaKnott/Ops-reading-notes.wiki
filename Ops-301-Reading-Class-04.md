## Readings: Routing

[VirtualBox Network Settings](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)

### Virtual machines running on VirtualBox can be connected to different networks. VirtualBox provides multiple network modes for virtual machines.


VirtualBox network modes:

+ Not Attached:  the network connection is missing, much like when you unplug the Ethernet network cable when using a physical network adapter. Useful for testing.

+ NAT: Enabled for a virtual network adapter by default. Guest OS on a VM can access hosts in a physical local area network (LAN) by using a virtual NAT (Network Address Translation) device. External networks, including the internet, are accessible from a guest OS. A guest machine is not accessible from a host machine, or from other machines in the network when the NAT mode is used for VirtualBox networking. This default network mode is sufficient for users who wish to use a VM just for internet access.

+ NAT Network: for multiple virtual machines, they can communicate with each other via the network

+ Bridged Adapter: connecting the virtual network adapter of a VM to a physical network to which a physical network adapter of the VirtualBox host machine is connected. A VM virtual network adapter uses the host network interface for a network connection.

    + Promiscuous mode. This mode allows a network adapter to pass all received traffic, no matter to which adapter the traffic is addressed. 
        + Deny. Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM. This option is set by default.
        + Allow VMs. All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.
        + Allow All. There are no restrictions in this mode. A VM network adapter can see all incoming and outgoing traffic.

+ Internal Network:
+ Host-Only Adapter
+ Generic Driver

VirtualBox VM's can use up to eight virtual network adapters, referred to as a network interface controller (NIC)

1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?

    Bridged adapter , the bridged network mode lets you filter data from the physical network adapter of the host. Can be used to run servers on VMs but must be fully accessible from a physical local area network. 

2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?

    Bridged adapter can be used to run servers on VMs that must be fully accessible from a physical local area network. When using the bridged network mode in VirtualBox, you can access a host machine, hosts of the physical network and external networks, including internet from a VM.

3. What are the three options of promiscuous mode and what does each do?
        + Deny. Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM. This option is set by default.
        + Allow VMs. All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.
        + Allow All. There are no restrictions in this mode. A VM network adapter can see all incoming and outgoing traffic.

4. What is Port Forwarding?

    Port forwarding is the process of intercepting traffic addressed to an IP address and port and redirecting traffic to a different IP address and/or port.

**Videos I watched:**

[Network Topologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/)

[Routing Technologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/)

[Dynamic Routing](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/)

[Network Switching](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-switching-overview-n10-008/)