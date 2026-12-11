# DHCP
	protocol to get ip adress from router or isp

# ARP
	to get ip of another device for communicate with each other
	in layer 2

# ICMP
	mainly used for network diagnostics and error reporting. Two popular commands rely on ICMP, and they are instrumental in network troubleshooting and network security. The commands are:

- `ping`: This command uses ICMP to test connectivity to a target system and measures the round-trip time (RTT). In other words, it can be used to learn that the target is alive and that its reply can reach our system.
- `traceroute`: This command is called `traceroute` on Linux and UNIX-like systems and `tracert` on MS Windows systems. It uses ICMP to discover the route from your host to the target.

# **Routing 

Protocols At-a-Glance (Comparison Table)**

|**Protocol**|**Type / Scope**|**Core Metric**|**Best Suited For**|**Key Characteristic**|
|---|---|---|---|---|
|**OSPF** (Open Shortest Path First)|Interior Gateway (Inside a single organization/network)|Link Cost (based on bandwidth)|Medium to large enterprise networks|Shares link states so every router has a **complete map** of the network.|
|**EIGRP** (Enhanced Interior Gateway Routing Protocol)|Interior Gateway (Cisco Proprietary)|Composite (Bandwidth, Delay, Load, Reliability)|Cisco-centric enterprise networks|Combines features of different routing types for **fast convergence**.|
|**BGP** (Border Gateway Protocol)|Exterior Gateway (Between different networks/ISPs)|Path Policies, AS Hops|The global Internet backbone|The only protocol used to route traffic **between autonomous networks** worldwide.|
|**RIP** (Routing Information Protocol)|Interior Gateway (Inside a network)|Hop Count (Max 15 hops)|Small, legacy, or simple networks|The simplest protocol; chooses paths strictly based on **the fewest routers crossed**.|

### **Key Differences Explained Simply**

- **Internal vs. External (Scope):**
    
    - **RIP, OSPF, and EIGRP** are _Interior Gateway Protocols (IGPs)_. They manage traffic _inside_ a single organization, company, or campus network.
        
    - **BGP** is an _Exterior Gateway Protocol (EGP)_. It operates on a global scale to pass traffic _between_ entirely separate networks (like passing data from your ISP to Google's network).
        
- **How They Measure "Best Path" (Metrics):**
    
    - **RIP** only cares about **quantity** (How many routers do I have to cross?).
        
    - **OSPF** and **EIGRP** care about **quality** (How fast is the link? Is there congestion?).
        
    - **BGP** cares about **policy and administrative rules** (Which path complies with commercial agreements and security policies across the globe?).
      

# NAT
==**The router can maintain approximately 65 thousand simultaneous TCP connections.**==

This limit is determined by the constraints of **Network Address Translation (NAT)** and the architecture of the **TCP protocol**. Because the TCP header uses a **16-bit field** for port numbers, there are only \(2^{16} = 65,536\) total possible ports available per public IP address (ranging from port 0 to 65535). Since every unique outbound connection tracked by the router's NAT table requires mapping to an external port, the physical pool of available ports caps the capacity at roughly **65,000 concurrent mappings** per public IP. [[1]

If you are working through the **TryHackMe Networking Essentials** module, the exact short answer required for the flag submission is **65**