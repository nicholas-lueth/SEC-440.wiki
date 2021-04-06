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
- Now we're going to install Pi-Hole on the system.
`sudo curl -sSL https://install.pi-hole.net | bash`
- Go through the installation wizard and pi-hole should be good to go with a web interface at http://192.168.1.39/admin to help manage the pi-hole. You will also be given a webpage password, remember to write it down so you can access the webpage. (ehvw4Faw)
- You can then change the password by using the following command `sudo pihole -a -p`

## Setting up DHCP Server:
- First, we're going to install the server end with `sudo apt-get install isc-dhcp-server -y`
- Once you work through the installation, we're going to need to set up the dhcpd.conf file. You'll need to change the values to match your network's configuration. You can view this information on your router or by typing `ip address` in the terminal on our pi-hole system.
`sudo nano /etc/dhcp/dhcpd.conf` <[EXAMPLE FILE](https://github.com/nicholas-lueth/SEC-440/blob/master/dhcpd.conf)>
- Once you've done that and you've restarted the service, you'll need to make your default DHCP on your router the address of our newly configured DHCP server.
- At this point, the DHCP server should be good to go, all you need to do is assign all of the user hosts to use DHCP.
- Helpful commands
  - `systemctl start isc-dhcp-server.service`
  - `systemctl stop isc-dhcp-server.service`
  - `systemctl restart isc-dhcp-server.service`
  - `systemctl status isc-dhcp-server.service`
  - `dhcp-lease-list`

## Setting up user VMs
- This portion is more open-ended than the rest of the project. You can choose any two user systems to test the Pi-Hole on. Since I could get a hold of some windows 10 VMs, I decided I would test this project on my own network, using a Kali VM and my host machines as user PCs.

## Sources:
https://digimoot.wordpress.com/2020/04/12/freenas-pi-hole-virtual-machine-install/
https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux
https://docs.pi-hole.net/ftldns/configfile/
https://www.youtube.com/watch?v=z2q0FYqWaV
https://vitux.com/how-to-setup-dhcp-server-on-ubuntu/

## Reflection:
The biggest issue I faced was actually recording the service operating effectively, the VM that I put the pi-hole and the DHCP server on ended up messing up the network a little bit and made it hard for me to wrap everything up. I was slowing down the speeds of the rest of the people who live with me who are also working on this project. For the future, I should probably test this very late at night so I don't disturb the rest of my housemates.