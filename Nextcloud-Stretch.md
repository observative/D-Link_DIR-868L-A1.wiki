[How to Install Nextcloud on Debian 9 Stretch](https://www.howtoforge.com/tutorial/install-nextcloud-server-and-client-on-debian-9/)  
  
1. root@chroot:\~/\# `apt-get install apache2 mariadb-server -y`  
2. root@chroot:\~/\# `systemctl start apache2`  
3. root@chroot:\~/\# `systemctl enable apache2`  
4. root@chroot:\~/\# `systemctl start mysql`  
5. root@chroot:\~/\# `systemctl enable mysql`  
6. root@chroot:\~/\# `apt-get install php7.0-xml php7.0 php7.0-cgi php7.0-cli php7.0-gd php7.0-curl php7.0-zip php7.0-mysql php7.0-mbstring wget unzip -y`  
7. root@chroot:\~/\# `mysql_secure_installation`  
8. root@chroot:\~/\# `mysql -u root -p`  
9. root@chroot:\~/\# `CREATE DATABASE nextclouddb;`  
10. root@chroot:\~/\# `CREATE USER 'nextcloud'@'localhost' IDENTIFIED BY 'yourpw';`  
11. root@chroot:\~/\# `GRANT ALL PRIVILEGES ON nextclouddb.* TO 'nextcloud'@'localhost';`  
12. root@chroot:\~/\# `FLUSH PRIVILEGES;`  
13. root@chroot:\~/\# `wget https://download.nextcloud.com/server/releases/latest.zip`  
14. root@chroot:\~/\# `unzip latest.zip`  
15. root@chroot:\~/\# `mv nextcloud /var/www/html/`  
16. root@chroot:\~/\# `chown -R www-data:www-data /var/www/html/nextcloud`  
17. root@chroot:\~/\# `cat >> /etc/apache2/sites-available/nextcloud.conf << 'EOF'`  
`<VirtualHost *:80>`  
`ServerAdmin youremail@youremaildomain.tld`  
`DocumentRoot "/var/www/html/nextcloud"`  
`ServerName 192.168.1.46`  
`<Directory "/var/www/html/nextcloud/">`  
`Options MultiViews FollowSymlinks`  
`AllowOverride All`  
`Order allow,deny`  
`Allow from all`  
`</Directory>`  
`TransferLog /var/log/apache2/nextcloud_access.log`  
`ErrorLog /var/log/apache2/nextcloud_error.log`  
`</VirtualHost>`  
`EOF`  
18. root@chroot:\~/\# `nano /etc/apache2/sites-available/nextcloud.conf`  
19. root@chroot:\~/\# `a2dissite 000-default`  
20. root@chroot:\~/\# `a2ensite nextcloud`  
21. root@chroot:\~/\# `systemctl restart apache2`  
22. root@chroot:\~/\# `apt-get install ufw -y`  
23. root@chroot:\~/\# `ufw enable`  
24. root@chroot:\~/\# `ufw allow 80`  
25. root@chroot:\~/\# `ufw allow 22`  
  
