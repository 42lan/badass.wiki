# Pull and build Docker images
Execute the script to pull `alpine:latest` used for hosts and build customized image `router_sucho` (from `frrouting/frr:latest`) for router.
```shell
cd p1
./build_images.sh
```
List Docker images
```shell
docker images
```

# Import GNS3 Project
<details>
<summary>Add Docker images into GNS3</summary>

```
GNS3 > Preferences > Docker > Docker containers > New > Existing image
```
> <details>
> <summary>host_sucho</summary><br>
> 
> ```
> Image    : alpine
> Name     : router_sucho
> Adapters : 4
> ```
> </details>
> <details>
> <summary>router_sucho</summary><br>
> 
> ```
> Image    : router_sucho (build from frrouting/frr by ./p1/build_images.sh)
> Name     : router_sucho
> Adapters : 4
> ```
> ```
> GNS3 > Preferences > Docker > Docker containers > router_sucho > Edit > Symbol > Browse > route_switch_processor
> ```
> </details>
</details>
<details>
<summary>Import the project</summary>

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

Once all nodes are up, run auxiliary console and list running processes on both the host machine `host_sucho` and the router `router_sucho`
```shell
ps
```


Check that required daemons **bgpd**, **ospfd** and **isisd** are running on the router `router_sucho` via `vtysh` console
```vtysh
show daemons
```

***

<details>
<summary>DEPRICATED: Don't need to configure IP</summary>

Set IP address to the host
```shell
ip address add 30.1.1.1/24 dev eth0
```
Check details of the interface `eth0`
```shell
ip address show eth0
```
</details>
