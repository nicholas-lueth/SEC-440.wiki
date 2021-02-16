# SEC-440-Project-1
## Setting up NAT for vyos1-nicholas.lueth:
```
configure
set nat source rule 15 description 'NAT FROM LAN to WAN'
set nat source rule 15 outbound-interface 'eth0'
set nat source rule 15 source address 10.0.5.0/24
set nat source rule 15 translation address 'masquerade'
set nat source rule 20 outbound-interface 'eth2'
set nat source rule 20 source address '10.0.5.0/24'
set nat source rule 20 translation address 'masquerade'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.6.0/24'
set nat source rule 10 translation address 'masquerade'
set nat destination rule 20 description 'OPT-HTTP'
set nat destination rule 20 destination port 80
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '10.0.6.10'
commit
save
```

## Setting up NAT for vyos2-nicholas.lueth:
```
configure
set nat source rule 15 description 'NAT FROM LAN to WAN'
set nat source rule 15 outbound-interface 'eth0'
set nat source rule 15 source address 10.0.5.0/24
set nat source rule 15 translation address 'masquerade'
set nat source rule 20 outbound-interface 'eth2'
set nat source rule 20 source address '10.0.5.0/24'
set nat source rule 20 translation address 'masquerade'
set nat source rule 10 outbound-interface 'eth0'
set nat source rule 10 source address '10.0.6.0/24'
set nat source rule 10 translation address 'masquerade'
set nat destination rule 20 description 'OPT-HTTP'
set nat destination rule 20 destination port 80
set nat destination rule 20 inbound-interface 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '10.0.6.10'
commit
save
```

## Configuring web02-nicholas.lueth:
* nmtui
  * Manual address assignment
    * IP: 10.0.5.101/24
    * Gateway: 10.0.5.1
    * DNS Server: 10.0.5.1, 10.0.5.2, 10.0.5.3
  * Hostname: web01-nicholas.lueth
vi /etc/ssh/sshd_config
* PermitRootLogin no
```
sudo firewall-cmd --zone=public --permanent --add-port=80/tcp
sudo firewall-cmd --zone=public --permanent --add-port=22/tcp
sudo firewall-cmd --reload
yum install -y httpd
systemctl restart sshd
systemctl restart httpd
```

## Configuring ha1-nicholas.lueth:
* sudo vi /etc/netplan/00-installer-config.yaml
  * Manual address assignment
    * IP: 10.0.6.11/24
    * Gateway: 10.0.6.1
    * DNS Server: 10.0.6.1, 8.8.8.8
* sudo hostname ha1-nicholas.lueth
```
sudo apt-get update
sudo apt-get install haproxy
sudo apt-get install keepalived
```
* sudo vi /etc/haproxy/haproxy.cfg
```
frontend www
     bind 10.0.6.10:80
     default_backend webapps
     option forwardfor
listen stats
     bind 10.0.6.11:80
     stats enable
backend webapps
     balance roundrobin
     server web01-nicholas.lueth 10.0.5.100:80 check
     server web02-nicholas.lueth 10.0.5.101:80 check
```
* sudo vi /etc/keepalived/keepalived.conf
```
vrrp_instance LB_VIP {
     interface ens160
     state MASTER
     priority 101
     virtual_router_id 50
     authentication {
          auth_type PASS
          auth_pass Ch@mpl@1n!21
     }
     virtual_ipaddress {
          10.0.6.10
     }
     track_script {
          chk_haproxy
     }
}
```
```
systemctl restart haproxy
systemctl restart keepalived
```

## Configuring ha2-nicholas.lueth:
* sudo vi /etc/netplan/00-installer-config.yaml
  * Manual address assignment
    * IP: 10.0.6.12/24
    * Gateway: 10.0.6.1
    * DNS Server: 10.0.6.1, 8.8.8.8
* sudo hostname ha2-nicholas.lueth
```
sudo apt-get update
sudo apt-get install haproxy
sudo apt-get install keepalived
```
* sudo vi /etc/haproxy/haproxy.cfg
```
frontend www
     bind 10.0.6.10:80
     default_backend webapps
     option forwardfor
listen stats
     bind 10.0.6.11:80
     stats enable
backend webapps
     balance roundrobin
     server web01-nicholas.lueth 10.0.5.100:80 check
     server web02-nicholas.lueth 10.0.5.101:80 check
```
* sudo vi /etc/keepalived/keepalived.conf
```
vrrp_instance LB_VIP {
     interface ens160
     state MASTER
     priority 101
     virtual_router_id 50
     authentication {
          auth_type PASS
          auth_pass Ch@mpl@1n!21
     }
     virtual_ipaddress {
          10.0.6.10
     }
     track_script {
          chk_haproxy
     }
}
```
```
systemctl restart haproxy
systemctl restart keepalived
```
## Reflection
