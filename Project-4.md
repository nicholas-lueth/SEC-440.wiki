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



## Reflection:
I spent a significant amount of time trying to figure out why my round robin wasn't working, and eventually through troubleshooting and identifying where the connection broke I found out that I forgot to change the translation address for one of my nat destination rules. After changing the address to the correct one, I was able to finish the lab. 