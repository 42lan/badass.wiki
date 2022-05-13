# vtysh
**FRRouting** provides Cisco-like command-line interface (CLI) called `vtysh` for configuring and displaying protocol state. 
<details>
<summary>View details</summary>

## Save current configuration
By default save into `/etc/frr/frr.conf`
```vtysh
write memory
```
## View the current operating configuration
```
show running-config
```
## Show list of running daemons
```vtysh
show daemons
```
## Show BGP/OSPF information
```vtysh
show ip bgp
show ip ospf
```
</details>

# Host configuration
<details>
<summary>View details</summary>

## Set IP address to the host
```shell
ip addr add 192.168.1.1/24 dev eth0
```
</details>