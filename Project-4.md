# SEC-440-Project-4
## Installing mariadb and PHP on Web1 and Web2:
```
yum install mariadb-server mariadb -y
yum install php php-mysql php-gd -y
systemctl start mariadb
mysql_secure_installation
systemctl enable mariadb.service
systemctl restart httpd.service
```

## Installing Wordpress on Web1 and Web2:
```
wget https://wordpress.org/latest.tar.gz
tar -xzf latest.tar.gz
rsync -avP wordpress/ /var/www/html/
mkdir /var/www/html/wp-content/uploads
chown -R apache:apache /var/www/html/*
cd /var/www/html
cp wp-config-sample.php wp-config.php
```
* vi wp-config.php
  * DB_NAME(webdb)
  * DB_USER(nick)
  * DB_PASSWORD(Ch@mpl@1n!21)
  * DB_HOST(10.0.5.150)

## Configuring u1-nicholas.lueth:
```
sudo adduser nick
sudo usermod -aG sudo nick
sudo -i
vi /etc/netplan/00-installer-config.yaml
```
### /etc/netplan/00-installer-config.yaml
```
network:
  ethernets:
    ens160:
      dhcp4: false
      addresses: [10.0.5.50/24]
      gateway4: 10.0.5.1
      nameservers:
        addresses: [10.0.5.1, 10.0.5.2, 10.0.5.3]
 version: 2
```
```
netplan apply
apt-get update
apt-get upgrade
apt-get install keepalived -y
apt install mariadb-server -y
mysql_secure_installation ([enter], y, Ch@mpl@1n!21, Ch@mpl@1n!21, y, y, y, y)
vi /etc/mysql/mariadb.conf.d/50-server.cnf
```
### /etc/mysql/mariadb.conf.d/50-server.cnf
```
bind-address = 10.0.5.50
```
### /etc/keepalived/keepalived.conf
```
global_defs {
  smtp_server localhost
  smtp_connect_timeout 30
}
vrrp_instance u1 {
  state MASTER
  interface ens160
  virtual_router_id 167
  priority 250
  advert_int 1
  authentication {
    auth_type PASS
    auth_pass Ch@mpl@1n!21
  }
  virtual_ipaddress {
    10.0.5.150/24
  }
}
```
```
systemctl restart mysql
ufw allow mysql
mysql -u root -p
```
### MySql Database:
```
CREATE DATABASE web;
CREATE USER 'nick'@'localhost' IDENTIFIED BY <password>;
GRANT ALL PRIVILEGES ON web.* TO 'nick'@'localhost';
CREATE USER 'nick'@'10.0.5.100' IDENTIFIED BY <password>;
GRANT ALL PRIVILEGES ON web.* TO 'nick'@'10.0.5.100';
FLUSH PRIVILEGES;
exit;
```
## Configuring u2-nicholas.lueth:
```
sudo adduser nick
sudo usermod -aG sudo nick
sudo -i
vi /etc/netplan/00-installer-config.yaml
```
### /etc/netplan/00-installer-config.yaml
```
network:
  ethernets:
    ens160:
      dhcp4: false
      addresses: [10.0.5.51/24]
      gateway4: 10.0.5.1
      nameservers:
        addresses: [10.0.5.1, 10.0.5.2, 10.0.5.3]
 version: 2
```
```
netplan apply
apt-get update
apt-get upgrade
apt-get install keepalived -y
apt install mariadb-server -y
mysql_secure_installation ([enter], y, Ch@mpl@1n!21, Ch@mpl@1n!21, y, y, y, y)
vi /etc/mysql/mariadb.conf.d/50-server.cnf
```
### /etc/mysql/mariadb.conf.d/50-server.cnf
```
bind-address = 10.0.5.51
```
### /etc/keepalived/keepalived.conf
```
global_defs {
  smtp_server localhost
  smtp_connect_timeout 30
}
vrrp_instance u2 {
  state MASTER
  interface ens160
  virtual_router_id 167
  priority 150
  advert_int 1
  authentication {
    auth_type PASS
    auth_pass Ch@mpl@1n!21
  }
  virtual_ipaddress {
    10.0.5.150/24
  }
}
```
```
systemctl restart mysql
ufw allow mysql
mysql -u root -p
```
### MySql Database:
```
CREATE DATABASE web;
CREATE USER 'nick'@'localhost' IDENTIFIED BY <password>;
GRANT ALL PRIVILEGES ON web.* TO 'nick'@'localhost';
CREATE USER 'nick'@'10.0.5.100' IDENTIFIED BY <password>;
GRANT ALL PRIVILEGES ON web.* TO 'nick'@'10.0.5.100';
FLUSH PRIVILEGES;
exit;
```
## Configuring u3-nicholas.lueth:
```
sudo adduser nick
sudo usermod -aG sudo nick
sudo -i
vi /etc/netplan/00-installer-config.yaml
```
### /etc/netplan/00-installer-config.yaml
```
network:
  ethernets:
    ens160:
      dhcp4: false
      addresses: [10.0.5.52/24]
      gateway4: 10.0.5.1
      nameservers:
        addresses: [10.0.5.1, 10.0.5.2, 10.0.5.3]
 version: 2
```
```
netplan apply
apt-get update
apt-get upgrade
apt-get install keepalived -y
apt install mariadb-server -y
mysql_secure_installation ([enter], y, Ch@mpl@1n!21, Ch@mpl@1n!21, y, y, y, y)
vi /etc/mysql/mariadb.conf.d/50-server.cnf
```
### /etc/mysql/mariadb.conf.d/50-server.cnf
```
bind-address = 10.0.5.52
```
### /etc/keepalived/keepalived.conf
```
global_defs {
  smtp_server localhost
  smtp_connect_timeout 30
}
vrrp_instance u3 {
  state MASTER
  interface ens160
  virtual_router_id 167
  priority 50
  advert_int 1
  authentication {
    auth_type PASS
    auth_pass Ch@mpl@1n!21
  }
  virtual_ipaddress {
    10.0.5.150/24
  }
}
```
```
systemctl restart mysql
ufw allow mysql
mysql -u root -p
```
### MySql Database:
```
CREATE DATABASE web;
CREATE USER 'nick'@'localhost' IDENTIFIED BY <password>;
GRANT ALL PRIVILEGES ON web.* TO 'nick'@'localhost';
CREATE USER 'nick'@'10.0.5.100' IDENTIFIED BY <password>;
GRANT ALL PRIVILEGES ON web.* TO 'nick'@'10.0.5.100';
FLUSH PRIVILEGES;
exit;
```
## Reflection:
Configurations seemed to be going well up until I had to connect the databases to the webservers. It was strange for me because I know how to do it normally without WordPress because I've done it for my capstone, but for whatever reason, I couldn't find the issue that was preventing me from connecting to the databases. Most of what I tried was changing and reverting back configurations, trying to see what might work. This unfortunately never gave me a positive result. 