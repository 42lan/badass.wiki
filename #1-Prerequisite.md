# Virtual Machine Xubuntu
Download and install [Xubuntu](https://xubuntu.org/)
```shell
export XUBUNTU_RELEASE=22.04
curl -LO http://ftp.free.fr/mirrors/ftp.xubuntu.com/releases/${XUBUNTU_RELEASE}/release/xubuntu-${XUBUNTU_RELEASE}-desktop-amd64.iso
curl -LO http://ftp.free.fr/mirrors/ftp.xubuntu.com/releases/${XUBUNTU_RELEASE}/release/SHA256SUMS
```
Configure the VM to high possible
<details>
<summary>1. Base memory</summary>

```
VM > Settings > System > Motherboard > Base Memory > 7372 MB
```
</details>
<details>
<summary>2. Processor</summary>

```
VM > Settings > System > Processor > Processor(s) > 8 CPUs
```
</details>
<details>
<summary>3. Video memory</summary>

```
VM > Settings > Display > Screen > Video Memory > 128 MB
```
</details>

# Installation of required software
Once the VM is configured, run the script `run.sh` located in `p1/` folder to install GNS3 and Docker.
```shell
./p1/run.sh
```

Modify console terminal in GNS3
> GNS3 > Edit > Preferences > General > Console applications > Console settings > Edit > Xfce4 Terminal
