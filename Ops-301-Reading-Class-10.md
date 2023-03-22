# Readings: Readings: VPC

[What is a virtual private cloud (VPC)?](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/)

1. How can one host within a VPC any services that need to be public?

    A virtual private cloud (VPC) is a secure, isolated private cloud hosted within a public cloud. VPC customers can run code, store data, host websites, and do anything else they could do in an ordinary private cloud, but the private cloud is hosted remotely by a public cloud provider. 

2. What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
    The publicly accessible part of a VPC is typically where resources are accessible from the internet and includes resources such as:

    + Public-facing web servers
    + Load balancers
    + API gateways
    + Bastion hosts for SSH access to instances
    + DNS servers that provide public domain name resolution
    + Publicly available databases

    The privately accessible part of a VPC is typically where internal resources are located and includes resources such as:

    + Application servers
    + Database servers
    + Cache servers
    + Internal load balancers
    + Internal API gateways
    + Intranet websites

3. What are the trade-offs of using a VPC vs traditional infrastructure?

    Scalability gives more computing resources on demand. Hybrid cloud deployment, to connect a VPC to a public cloud or to on-premises infrastructure via the VPN. Cloud-hosted websites and applications typically perform better than those hosted on local on-premises servers. The public cloud providers that offer VPCs often have more resources for updating and maintaining the infrastructure.


### I watched the following Videos:
