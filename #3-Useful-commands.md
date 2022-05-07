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

# VirtualBox Guest Additions
<details>
<summary>View details</summary>

## Prerequisite packages
Install prerequisite packages first, then install Guest Additions.
```shell
sudo apt-get install gcc make perl
```

## Install VirtualBox Guest Additions
1. Insert **Guest Addition CD Image** on `Devices` tab
2. Run `/media/VBox_GAs_6.1.-32/autorun.sh`

## Enable shared clipboard
```
VM > Devices > Shared Clipboard > Bidirectional
```
</details>