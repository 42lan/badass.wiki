**[GNS3](https://www.gns3.com/)** (Graphical Network Simulator) is an open source network software emulator.

**[vtysh](http://docs.frrouting.org/projects/dev-guide/en/latest/vtysh.html)** (virtual teletype shell) is a command line interface for routing software FRR.

**[FRR](https://frrouting.org/)** (FRRouting or Free Range Routing) is a free and open source network routing software suite for Unix-like platforms.

**[Docker](https://www.docker.com/)** is a software framework for building, running, and managing containers.

**[AS](https://en.wikipedia.org/wiki/Autonomous_system_(Internet))** (Autonomous Systems) is a large network or group of networks that are  managed, controlled and supervised by a single entity or organization.

**[VLAN](https://en.wikipedia.org/wiki/Virtual_LAN)** (Virtual LAN) is a virtual local area network (same as a physical LAN), allowing end users to be grouped together even if they are not on the same physical network. One of the main purpose of VLAN is to decrease the broadcast area.

**[VXLAN](https://en.wikipedia.org/wiki/Virtual_Extensible_LAN)** (Virtual eXtensible LAN)

**[BGP](https://en.wikipedia.org/wiki/Border_Gateway_Protocol)** (Border Gateway Protocol) is a protocol designed to exchange routing and reachability information among autonomous systems (AS) on the Internet.

**MP-BGP**

**[EVPN](https://en.wikipedia.org/wiki/Ethernet_VPN)** (Ethernet VPN)

**VPLS**

**MPLS**

**NLRI**

**OSPF**
<details>
<summary>View details on OSPF</summary>

> (ref: [https://www.youtube.com/watch?v=pvuaoJ9YzoI](https://www.youtube.com/watch?v=pvuaoJ9YzoI))
> - OSPF is one of the Link State Dynamic Protocol. But before, what is Link State Dynamic Protocol?
> 
>   - Beforehand, Dynamic Routing is the a [technique of finding the best path for the data to travel over a network](https://www.geeksforgeeks.org/what-is-dynamic-routing-in-computer-network/), and there are couple protocols that enables Dynamic Routing.
> 
>   - It can be categorized as three different types by the algorithm, and there are **Distance Vector**(IGP), **Link State** (IGP), and **Path Vector** (EGP). OSPF is a protocol that uses Link State
> 
> - **OSPF** stands for **Open Shortest Path First**
> 
>   - uses the Shortest Path First algorithm (=Dijkstra's Algorithm)
>   
>   - Routers store informations about the networks in the LSAs, which are stored in the LSDB
>     - LSA: Link State Advertisements
>     - LSDB: Link State Database
> 
>   - Routers will flood LSAs until all routers in OSPF areas are develop the same map of the network
> 
> - In summary, OSPF consist of three main steps in process of sharing LSAs and determining the best routes
> 1. Becoming neighbors with other routers
> 2. Exchanging LSAs with neighbor routers
> 3. Calculates the best routes, and inserting into routing table
> 
> ### OSPF Areas 
> - OSPF uses Areas to divide up networks
> 
>   - An **Area** is set of routers and links that share the same LSDB
>   - The **Backbone Area** is an area that all other areas must connect to
>   - Routers with all interfaces in the same area are called **internal routers**
>   - Routers with interfaces in multiple areas are called area border routers (ABRs)
>   - Routers connected to the backbone area are called backbone routers
>   - An **Intra-area route** is a route to a destination inside the same OSPF area
>   - An **Interarea route** is a route to a destination in a different OSPF area
> 
> - OSPF areas should be contiguous
> - All OSPF areas must have at least one ABR connected to the backbone area
> - OSPF interfaces in the same subnet must be in the same area.
</details>

**[Route reflection router](https://fr.wikipedia.org/wiki/Route_reflector)** ([2](https://networklessons.com/bgp/bgp-route-reflector)) is one method to get rid of the full-mesh of IBGP peers.

**Spine**

**Leafs**