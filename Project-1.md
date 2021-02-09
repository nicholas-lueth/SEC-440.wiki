# SEC-440-Project-1
## Configuring vyos1-nicholas.lueth:
* Connect 3 Network Interfaces
  * Interface 0 = WAN
  * Interface 1 = LAN
  * Interface 2 = OPT

```
configure
set system name-server 10.0.17.2
set system host-name vyos1-nicholas.lueth

del interfaces ethernet eth0 address dhcp
set interfaces ethernet eth0 address 10.0.17.27/24
set interfaces ethernet eth1 address 10.0.5.2/24
set interfaces ethernet eth2 address 10.0.6.2/24
set interfaces ethernet eth0 description WAN
set interfaces ethernet eth1 description LAN
set interfaces ethernet eth2 description OPT

set nat source rule 10 description “NAT FROM LAN to WAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade

set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.5.100

set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 10.0.5.100

set nat source rule 20 description "NAT from OPT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade

set service dns forwarding listen-address 10.0.5.2
set service dns forwarding listen-address 10.0.6.2
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding system

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set high-availability vrrp group langroup17 interface eth1
set high-availability vrrp group langroup17 no-preempt
set high-availability vrrp group langroup17 priority 255
set high-availability vrrp group langroup17 virtual-address 10.0.5.1/24
set high-availability vrrp group langroup17 vrid 1

set high-availability vrrp group optgroup17 interface eth2
set high-availability vrrp group optgroup17 no-preempt
set high-availability vrrp group optgroup17 priority 255
set high-availability vrrp group optgroup17 virtual-address 10.0.6.1/24
set high-availability vrrp group optgroup17 vrid 2

set high-availability vrrp group wangroup17 interface eth0
set high-availability vrrp group wangroup17 no-preempt
set high-availability vrrp group wangroup17 priority 255
set high-availability vrrp group wangroup17 virtual-address 10.0.17.87/24
set high-availability vrrp group wangroup17 vrid 167

commit
save
```

## Configuring vyos2-nicholas.lueth:
* Connect 3 Network Interfaces
  * Interface 0 = WAN
  * Interface 1 = LAN
  * Interface 2 = OPT

```
configure
set system name-server 10.0.17.2
set system host-name vyos2-nicholas.lueth

del interface ethernet eth0 address dhcp
set interfaces ethernet eth0 address 10.0.17.67/24
set interfaces ethernet eth1 address 10.0.5.3/24
set interfaces ethernet eth2 address 10.0.6.3/24
set interfaces ethernet eth0 description WAN
set interfaces ethernet eth1 description LAN
set interfaces ethernet eth2 description OPT

set nat source rule 10 description “NAT FROM LAN to WAN”
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.5.0/24
set nat source rule 10 translation address masquerade

set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth0
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.5.100

set nat destination rule 20 destination port 22
set nat destination rule 20 inbound-interface eth0
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 10.0.5.100

set nat source rule 20 description "NAT from OPT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade

set service dns forwarding listen-address 10.0.5.3
set service dns forwarding listen-address 10.0.6.3
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding allow-from 10.0.6.0/24
set service dns forwarding system

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set high-availability vrrp group langroup17 interface eth1
set high-availability vrrp group langroup17 no-preempt
set high-availability vrrp group langroup17 priority 254
set high-availability vrrp group langroup17 virtual-address 10.0.5.1/24
set high-availability vrrp group langroup17 vrid 1

set high-availability vrrp group optgroup17 interface eth2
set high-availability vrrp group optgroup17 no-preempt
set high-availability vrrp group optgroup17 priority 254
set high-availability vrrp group optgroup17 virtual-address 10.0.6.1/24
set high-availability vrrp group optgroup17 vrid 2

set high-availability vrrp group wangroup17 interface eth0
set high-availability vrrp group wangroup17 no-preempt
set high-availability vrrp group wangroup17 priority 254
set high-availability vrrp group wangroup17 virtual-address 10.0.17.87/24
set high-availability vrrp group wangroup17 vrid 167

commit
save
```

## Configuring web01-nicholas.lueth:
* nmtui
  * Manual address assignment
    * IP: 10.0.5.100/24
    * Gateway: 10.0.5.1
    * DNS Server: 10.0.5.1, 10.0.5.2, 10.0.5.3
  * Hostname: web01-nicholas.lueth
```
sudo firewall-cmd --zone=public --permanent --add-port=80/tcp
sudo firewall-cmd --zone=public --permanent --add-port=22/tcp
sudo firewall-cmd --reload
yum install -y httpd
systemctl restart sshd
systemctl restart httpd
```
vi /etc/ssh/sshd_config
* PermitRootLogin no

## Configuring xubuntu-lan-nicholas.lueth:
* nmtui
  * Manual address assignment
    * IP: 10.0.5.6/24
    * Gateway: 10.0.5.2
    * DNS Server: 10.0.5.1, 10.0.5.2, 10.0.5.3
  * Hostname: xubuntu-lan-nicholas.lueth

## Configuring xubuntu-wan-nicholas.lueth:
* nmtui
  * Manual address assignment
    * IP: 10.0.17.47/24
    * Gateway: 10.0.17.2
    * DNS Server: 10.0.17.2, 10.0.5.82
  * Hostname: xubuntu-wan-nicholas.lueth


## Configuring MFA
```
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
sudo yum install google-authenticator
google-authenticator (y, y, y, n, y)
sudo nano /etc/pam.d/sshd
- auth required pam_google_authenticator.so
sudo nano /etc/ssh/sshd_config
- ClientAliveInterval 100
- ClientAliveCountMax 2
- AuthenticationMethods keyboard-interactive
sudo systemctl restart sshd.service
```

## Reflection
Since I had done most of this lab last semester, setting up the VMs wasn't extremely difficult. I ran into a lot of trouble setting up the multifactor authentication for SSH. There came a point where I had to reinstall ssh packages just to get a fresh start. I for a second I even messed up my sudo file. Eventually, after hours of trial and error, I was able to slowly fix the issue by referencing the security logs and playing around with the new lines I added to the sshd_config file. 