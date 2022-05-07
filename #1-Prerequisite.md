# Installation of virtual machine running Xubuntu
Download and install [Xubuntu](https://xubuntu.org/)
```shell
curl -LO http://ftp.free.fr/mirrors/ftp.xubuntu.com/releases/22.04/release/xubuntu-22.04-desktop-amd64.iso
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

# Enable port forwarding
```
VM > Network > Adapter 1 > Attached to > NAT
VM > Network > Adapter 1 > Advanced > Port Forwarding > ssh:TCP::4242::22
```

# VirtualBox Guest Additions
## Prerequisite packages
Install prerequisite packages first, then install Guest Additions.
```shell
sudo apt-get install -y gcc make perl
```

## Install VirtualBox Guest Additions
1. Insert **Guest Addition CD Image** on `Devices` tab
2. Run `/media/VBox_GAs_6.1.-32/autorun.sh`

## Enable shared clipboard
```
VM > Devices > Shared Clipboard > Bidirectional
```

# Installation of required software
Once the VM is configured, run the script `run.sh` located in root directory to install prerequisites for this project: **GNS3** and **Docker**
```shell
./run.sh
```

Modify console terminal in GNS3 to interact with containers through command line
> GNS3 > Edit > Preferences > General > Console applications > Console settings > Edit > Xfce4 Terminal
