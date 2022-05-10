# Import & start
<details>
<summary>Import the p3 project</summary>

```
GNS3 > File > Import portable project
```
</details>
<details>
<summary>Start all nodes in the Control tab</summary>

```
GNS3 > Control > Start/Resume all nodes
```
</details>

# Configuration of hosts

<details>
<summary>View details</summary>

> <details>
> <summary>host_sucho-1</summary>
> 
> Attribute the IP address to the `eth1` interface of `host_sucho-1`
> ```shell
> ip address add 20.1.1.1/24 dev eth1
> ip address show eth1
> ```
> </details>
> <details>
> <summary>host_sucho-2</summary>
> 
> Attribute the IP address to the `eth0` interface of `host_sucho-2`
> ```shell
> ip address add 20.1.1.2/24 dev eth0
> ip address show eth0
> ```
> </details>
> <details>
> <summary>host_sucho-3</summary>
> 
> Attribute the IP address to the `eth0` interface of `host_sucho-1`
> ```shell
> ip address add 20.1.1.3/24 dev eth0
> ip address show eth0
> ```
> </details>
</details>

# Configuration of Spine router
Run auxiliary console on router `router_sucho-1`

<details>
<summary>View details</summary>

> Turn off IPv6 forwarding to avoid sending [Neighbor Discovery messages](https://en.wikipedia.org/wiki/Neighbor_Discovery_Protocol).
> ```vtysh
> no ipv6 forwarding
> ```
> Set the IP addresses on the following interfaces `eth0`, `eth1`, `eth2` and `lo`
> ```vtysh
> interface eth0
>  ip address 10.1.1.1/30
> exit
> interface eth1
>  ip address 10.1.1.5/30
> exit
> interface eth2
>  ip address 10.1.1.9/30
> exit
> interface lo
> ip address 1.1.1.1/32
> exit
> ```
> Enter in configuration of routing process BGP with AS number **1**
> ```vtysh
> router bgp 1
> ```
> Create a BGP peer-group tagged **DYNAMIC**, assign it to AS number **1** and set BGP to use the IP address of the `lo` interface when talking to a neighbor.
> ```vtysh
> neighbor DYNAMIC peer-group
> neighbor DYNAMIC remote-as 1
> neighbor DYNAMIC update-source lo
> ```
> Configure BGP dynamic neighbors listen on specified TRUSTED range and add then to specified peer group
> ```vtysh
> bgp listen range 1.1.1.0/24 peer-group DYNAMIC
> ```
> Configure a neighbor in peer group **DYNAMIC** as Route Reflector client
> ```vtysh
> address-family l2vpn evpn
>   neighbor DYNAMIC activate
>   neighbor DYNAMIC route-reflector-client
> exit-address-family
> ```
> Finally, enable routing process OSPF on all IP networks on area **0**
> ```vtysh
> router ospf
>   network 0.0.0.0/0 area 0
> ```
</details>

# Configuration of Leaf routers
Once all nodes are up, run auxiliary console on routers `router_sucho-2`, `router_sucho-3` and `router_sucho-4`.
<details>
<summary>View details</summary>

> <details>
> <summary>router_sucho-2</summary>
> 
> Create VLAN with ID/VNI **10** named **vxlan10** on `router_sucho-2` and bring it up
> ```vtysh
> ip link add name vxlan10 type vxlan id 10 dev eth0 dstport 4789
> ip link set dev vxlan10 up
> ```
> Create bridge interface named `br0` of type bridge, bring it up and check if it has `UP` status
> ```vtysh
> ip link add name br0 type bridge
> ip link set dev br0 up
> ip link show br0
> ```
> Add `eth1` and `vxlan10` interfaces to `br0`
> ```vtysh
> brctl addif br0 eth1
> brctl addif br0 vxlan10
> ```
> Set the IP address and enable OSPF on `eth0` interface
> ```vtysh
> interface eth0
>  ip address 10.1.1.2/30
>  ip ospf area 0
> exit
> ```
> Set the IP address and enable OSPF on `lo` interface
> ```vtysh
> interface lo
>  ip address 1.1.1.2/32
>  ip ospf area 0
> exit
> ```
> </details>
> <details>
> <summary>router_sucho-3</summary>
> 
> Create VLAN with ID/VNI **10** named **vxlan10** on `router_sucho-3` and bring it up
> ```vtysh
> ip link add name vxlan10 type vxlan id 10 dev eth1 dstport 4789
> ip link set dev vxlan10 up
> ```
> Create bridge interface named `br0` of type bridge, bring it up and check if it has `UP` status
> ```vtysh
> ip link add name br0 type bridge
> ip link set dev br0 up
> ip link show br0
> ```
> Add `eth0` and `vxlan10` interfaces to `br0`
> ```vtysh
> brctl addif br0 eth0
> brctl addif br0 vxlan10
> ```
> Set the IP address and enable OSPF on `eth1` interface
> ```vtysh
> interface eth1
>  ip address 10.1.1.6/30
>  ip ospf area 0
> exit
> ```
> Set the IP address and enable OSPF on `lo` interface
> ```vtysh
> interface lo
>  ip address 1.1.1.3/32
>  ip ospf area 0
> exit
> ```
> </details>
> <details>
> <summary>router_sucho-4</summary>
> 
> Create VLAN with ID/VNI **10** named **vxlan10** on `router_sucho-4` and bring it up
> ```vtysh
> ip link add name vxlan10 type vxlan id 10 dev eth2 dstport 4789
> ip link set dev vxlan10 up
> ```
> Create bridge interface named `br0` of type bridge, bring it up and check if it has `UP` status
> ```vtysh
> ip link add name br0 type bridge
> ip link set dev br0 up
> ip link show br0
> ```
> Add `eth0` and `vxlan10` interfaces to `br0`
> ```vtysh
> brctl addif br0 eth0
> brctl addif br0 vxlan10
> ```
> Set the IP address and enable OSPF on `eth1` interface
> ```vtysh
> interface eth1
>  ip address 10.1.1.10/30
>  ip ospf area 0
> exit
> ```
> Set the IP address and enable OSPF on `lo` interface
> ```vtysh
> interface lo
>  ip address 1.1.1.4/32
>  ip ospf area 0
> exit
> ```
> </details>
> <details>
> <summary>On all leaf routers</summary>
> 
> Turn off IPv6 forwarding to avoid sending [Neighbor Discovery messages](https://en.wikipedia.org/wiki/Neighbor_Discovery_Protocol).
> ```vtysh
> no ipv6 forwarding
> ```
> Enable a routing process BGP and specify a BGP neighbor with AS number **1**, set BGP to use the IP address of the `lo` interface when talking to a neighbor and Enable the Address Family for neighbor `1.1.1.1` and advertise all local VNIs
> ```vtysh
> router bgp 1
>  neighbor 1.1.1.1 remote-as 1
>  neighbor 1.1.1.1 update-source lo
>  address-family l2vpn evpn
>   neighbor 1.1.1.1 activate
>   advertise-all-vni
>  exit-address-family
> exit
> ```
> Finally, enable a routing process OSPF
> ```vtysh
> router ospf
> ```
> </details>
</details>