# Import & start
<details>
<summary>Import the p2 project</summary>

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
> ip address add 30.1.1.1/24 dev eth1
> ip address show eth1
> ```
> </details>
> <details>
> <summary>host_sucho-2</summary>
> 
> Attribute the IP address to the `eth1` interface of `host_sucho-2`
> ```shell
> ip address add 30.1.1.2/24 dev eth1
> ip address show eth1
> ```
> </details>
</details>

# Configuration of routers
Once all nodes are up, run auxiliary console on both routers `router_sucho-1` and `router_sucho-2`.

## Static discovering
<details>
<summary>View details</summary>

> <details>
> <summary>router_sucho-1</summary>
> 
> Attribute and IP address to `eth0` interface to the `router_sucho-1`
> ```shell
> ip address add 10.1.1.1/24 dev eth0
> ```
> Create VLAN with ID/VNI `10` named `vxlan10` on `router_sucho-1` and bring it up
> ```shell
> ip link add name vxlan10 type vxlan id 10 dev eth0 local 10.1.1.1 remote 10.1.1.2 dstport 4789
> ip link set dev vxlan10 up
> ```
> Create bridge interface named `br0` of type `bridge`, bring it up and check if it has `UP` status
> ```shell
> ip link add br0 type bridge
> ip link set dev br0 up
> ip link show br0
> ```
> Add `eth1` and `vxlan10` interfaces to `br0`
> ```shell
> brctl addif br0 eth1
> brctl addif br0 vxlan10
> brctl show br0
> ```
> Then, check that `eth1` and `vxlan10` interfaces is part of bridge `br0`
> ```shell
> ip link show eth1
> ip link show vxlan10
> ```
> </details>
> <details>
> <summary>router_sucho-2</summary>
> 
> Attribute and IP address to `eth0` interface to the `router_sucho-2`
> ```shell
> ip address add 10.1.1.2/24 dev eth0
> ```
> Create VLAN with ID/VNI `10` named `vxlan10` on `router_sucho-2` and bring it up
> ```shell
> ip link add name vxlan10 type vxlan id 10 dev eth0 local 10.1.1.2 remote 10.1.1.1 dstport 4789
> ip link set dev vxlan10 up
> ```
> Create bridge interface named `br0` of type `bridge`, bring it up and check if it has `UP` status
> ```shell
> ip link add br0 type bridge
> ip link set dev br0 up
> ip link show br0
> ```
> Add `eth1` and `vxlan10` interfaces to `br0`
> ```shell
> brctl addif br0 eth1
> brctl addif br0 vxlan10
> brctl show br0
> ```
> Then, check that `eth1` and `vxlan10` interfaces is part of bridge `br0`
> ```shell
> ip link show eth1
> ip link show vxlan10
> ```
> </details>
</details>

## Dynamic discovering</summary>
<details>
<summary>View details</summary>


> <details>
> <summary>router_sucho-1</summary>
> 
> Attribute and IP address to `eth0` interface of the `router_sucho-1`
> ```shell
> ip address add 10.1.1.1/24 dev eth0
> ```
> </details>
> <details>
> <summary>router_sucho-2</summary>
> 
> Attribute and IP address to `eth0` interface of the `router_sucho-2`
> ```shell
> ip address add 10.1.1.2/24 dev eth0
> ```
> </details>
> <details>
> <summary>On both routers router_sucho-1 and router_sucho-2</summary>
>
> Create VLAN with ID/VNI `10` named `vxlan10` on `router_sucho-1` with multicast group ID address and bring it up
> ```shell
> ip link add name vxlan10 type vxlan id 10 dev eth0 group 239.1.1.1 dstport 4789
> ip link set dev vxlan10 up
> ```
> Create bridge interface named `br0` of type `bridge`, bring it up and check if it has `UP` status
> ```shell
> ip link add br0 type bridge
> ip link set dev br0 up
> ip link show br0
> ```
> Add `eth1` and `vxlan10` interfaces to `br0`
> ```shell
> brctl addif br0 eth1
> brctl addif br0 vxlan10
> brctl show br0
> ```
> Then, check that `eth1` and `vxlan10` interfaces is part of bridge `br0`
> ```shell
> ip link show eth1
> ip link show vxlan10
> ```
> </details>
</details>


# Capture packets using Wireshark



***
**VNI** - Virtual Network Identifier (for VXLAN)


***
```shell
for i in $(docker ps -q); do echo "$i: $(docker exec $i hostname)"; done
```