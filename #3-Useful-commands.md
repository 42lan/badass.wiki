# vtysh
**FRRouting** provides Cisco-like command-line interface (CLI) called `vtysh` for configuring and displaying protocol state. 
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

# VirtualBox Guest Additions

show ip bgp
show ip ospf
```

# Host configuration
## Set IP address to the host
```shell
ip addr add 192.168.1.1/24 dev eth0
```

# VirtualBox Guest Additions (for sharing clipboards)
```
sudo apt-get install gcc make perl
```
- Install prerequisite packages first, then install Guest Additions.
## For VirtualBox Guest Additions
1. `Insert Guest Addition CD Image` on `Devices`
2. run `/media/VBox_GAs_6.1.-32/autorun.sh`

## For sharing clipboards
On VirtualBox Window:
- `Devices > Shared Clipboard > at your choice`