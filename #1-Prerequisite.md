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

# Prerequisite packages
Install prerequisite packages
```shell
sudo apt-get install -y gcc git make openssh-server perl
```

# Enable port forwarding
```
VM > Network > Adapter 1 > Attached to > NAT
VM > Network > Adapter 1 > Advanced > Port Forwarding > ssh:tcp::4242::22
```

# VirtualBox Guest Additions

## Install VirtualBox Guest Additions
Insert **Guest Addition CD Image** on `Devices` tab
```shell
sudo /media/badass/VBox_GAs_6.1.32/VBoxLinuxAdditions.run
sudo reboot
```

## Enable shared clipboard
```
VM > Devices > Shared Clipboard > Bidirectional
```

## Resize the virtual screen
/!\ Do not scale Virtual screen (>100%) which may freeze the session
```
VM > View > Virtual Screen 1 > Resize to 1920x1200
VM > View > Virtual Screen 1 > Scale to 100% 
```

# Installation of required software
Run the script `run.sh` located in root directory to install prerequisites for this project: **GNS3** and **Docker**
```shell
git clone https://github.com/42lan/badass
cd badass
./run.sh
```
Once the script is executed, logout and login to apply modification on user
```shell
xfce4-session-logout --logout
```
# GNS3
Modify console terminal in GNS3 to interact with containers through command line
```
GNS3 > Edit > Preferences > General > Console applications > Console settings > Edit > Xfce4 Terminal
```