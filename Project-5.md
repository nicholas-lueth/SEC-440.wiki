# SEC-440-Project-5
## Setting up the Ubuntu VM:
- Make sure the VM is bridged to the network you'd like to use it on.
- First, we are going to install some important packages.
```
sudo apt update
sudo apt upgrade
sudo apt install net-tools
sudo apt install curl
```
- We are going to need to statically set the IP address so other systems can rely on it for DNS without the fear of the IP changing to something else due to DHCP.
sudo nano /etc/netplan/01-network-manager-all.yaml
```
# Let NetworkManager manage all devices on this system
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens33:
      dhcp4: False
      addresses: [192.168.1.39/24]
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```
- Then we will apply the netplan with `sudo netplan apply` then reboot.

## Installing Pi-Hole:

## Setting up user VM

## Reflection:
