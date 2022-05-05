# vtysh
**FRRouting** provides Cisco-like command-line interface (CLI) called `vtysh` for configuring and displaying protocol state. 
## Save current configuration
By default save into `/etc/frr/frr.conf`
```
write memory
```
## View the current operating configuration
```
show running-config
```
## Show list of running daemons
```
show daemons
```