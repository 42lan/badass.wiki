## VXLAN
- vtep
- vni

## RR (Route Reflector)
- in progress; https://networklessons.com/bgp/bgp-route-reflector

## l2vpn evpn (Layer 2 VPN, Ethernet VPN)

## OSPF (ref: [https://www.youtube.com/watch?v=pvuaoJ9YzoI](https://www.youtube.com/watch?v=pvuaoJ9YzoI))

- OSPF is one of the Link State Dynamic Protocol. But before, what is Link State Dynamic Protocol?

  - Beforehand, Dynamic Routing is the a [technique of finding the best path for the data to travel over a network](https://www.geeksforgeeks.org/what-is-dynamic-routing-in-computer-network/), and there are couple protocols that enables Dynamic Routing.

  - It can be categorized as three different types by the algorithm, and there are **Distance Vector**(IGP), **Link State** (IGP), and **Path Vector** (EGP). OSPF is a protocol that uses Link State

- **OSPF** stands for **Open Shortest Path First**

  - uses the Shortest Path First algorithm (=Dijkstra's Algorithm)
  
  - Routers store informations about the networks in the LSAs, which are stored in the LSDB
    - LSA: Link State Advertisements
    - LSDB: Link State Database

  - Routers will flood LSAs until all routers in OSPF areas are develop the same map of the network

- In summary, OSPF consist of three main steps in process of sharing LSAs and determining the best routes
1. Becoming neighbors with other routers
2. Exchanging LSAs with neighbor routers
3. Calculates the best routes, and inserting into routing table

### OSPF Areas 
- OSPF uses Areas to divide up networks

  - An **Area** is set of routers and links that share the same LSDB
  - The **Backbone Area** is an area that all other areas must connect to
  - Routers with all interfaces in the same area are called **internal routers**
  - Routers with interfaces in multiple areas are called area border routers (ABRs)
  - Routers connected to the backbone area are called backbone routers
  - An **Intra-area route** is a route to a destination inside the same OSPF area
  - An **Interarea route** is a route to a destination in a different OSPF area

- OSPF areas should be contiguous
- All OSPF areas must have at least one ABR connected to the backbone area
- OSPF interfaces in the same subnet must be in the same area.


