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

```




## Installing Pi-Hole:

## Setting up user VM

## Reflection:
