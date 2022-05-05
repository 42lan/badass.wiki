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

# Static discovering

<details>
<summary>Configuration of routers</summary>

Once all nodes are up, run auxiliary console on both routers `router_sucho-1` and `router_sucho-2`.

Create bridge interface named `br0` of type `bridge`, bring it up and check if it has `UP` status
```shell
ip link add br0 type bridge
ip link set dev br0 up
ip link show br0
```
Attribute and IP address to `eth0` interface, create VLAN with ID/VNI `10` named `vxlan10` on `router_sucho-1`, attribute to it an IP address and bring it up
```shell
ip address add 10.1.1.1/24 dev eth0
ip link add name vxlan10 type vxlan id 10 dev eth0 local 10.1.1.1 remote 10.1.1.2 dstport 4789
ip address add 20.1.1.1/24 dev vxlan10
ip link set dev vxlan10 up
ip -details link show vxlan10
```
Attribute and IP address to `eth0` interface, create same VLAN with ID/VNI `10` named `vxlan10` on `router_sucho-2`, attribute to it an IP address and bring it up
```shell
ip address add 10.1.1.2/24 dev eth0
ip link add name vxlan10 type vxlan id 10 dev eth0 local 10.1.1.2 remote 10.1.1.1 dstport 4789
ip address add 20.1.1.2/24 dev vxlan10
ip link set dev vxlan10 up
ip -details link show vxlan10
```

Add `eth1` and `vxlan10` interfaces to `br0` on both routers
```shell
brctl addif br0 eth1
brctl addif br0 vxlan10
brctl show br0
```

Then, check that `eth1` and `vxlan10` interfaces is part of bridge `br0` on both routers
```shell
ip link show eth1
13: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel master ==>br0<== state UNKNOWN mode DEFAULT group default qlen 1000
    link/ether 06:80:51:6f:57:a0 brd ff:ff:ff:ff:ff:ff
ip link show vxlan10
4: vxlan10: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master ==>br0<== state UNKNOWN mode DEFAULT group default qlen 1000
    link/ether 02:31:33:f4:0c:ba brd ff:ff:ff:ff:ff:ff
```
</details>
<details>
<summary>Configuration of hosts</summary>

Attribute IP address to the `eth1` interface on `host_sucho-1`
```shell
ip address add 30.1.1.1/24 dev eth1
ip address show eth1
```
Attribute IP address to the `eth1` interface on `host_sucho-2`
```shell
ip address add 30.1.1.2/24 dev eth1
ip address show eth1
ping 30.1.1.1
```
</details>

<details>
<summary>Capture packets using Wireshark</summary>

</details>

# Dynamic discovering

<details>
## Configuration of routers
</details>

***
**VNI** - Virtual Network Identifier


***
```shell
for i in $(docker ps -q); do echo "$i: $(docker exec $i hostname)"; done
```