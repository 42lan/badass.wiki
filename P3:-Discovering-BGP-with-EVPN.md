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
