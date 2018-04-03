1. apt-get install apache2 mariadb-server -y
2. systemctl start apache2
3. systemctl enable apache2
4. systemctl start mysql
5. systemctl enable mysql
6. apt-get install php7.0-xml php7.0 php7.0-cgi php7.0-cli php7.0-gd php7.0-curl php7.0-zip php7.0-mysql php7.0-mbstring wget unzip -y
7. mysql_secure_installation
8. mysql -u root -p
9. CREATE DATABASE nextclouddb;
10. CREATE USER 'nextcloud'@'localhost' IDENTIFIED BY 'yourpw';
11. GRANT ALL PRIVILEGES ON nextclouddb.* TO 'nextcloud'@'localhost';
12. FLUSH PRIVILEGES;
13. \q
14. wget https://download.nextcloud.com/server/releases/latest.zip
15. unzip latest.zip
16. mv nextcloud /var/www/html/
17. chown -R www-data:www-data /var/www/html/nextcloud
18. nano /etc/apache2/sites-available/nextcloud.conf
19. fill in this:
<VirtualHost *:80>
ServerAdmin youremail@youremaildomain.tld
DocumentRoot "/var/www/html/nextcloud"
ServerName 192.168.1.46
<Directory "/var/www/html/nextcloud/">
Options MultiViews FollowSymlinks
AllowOverride All
Order allow,deny
Allow from all
</Directory>
TransferLog /var/log/apache2/nextcloud_access.log
ErrorLog /var/log/apache2/nextcloud_error.log
</VirtualHost>
20. a2dissite 000-default
21. a2ensite nextcloud
22. systemctl restart apache2
23. apt-get install ufw -y
24. ufw enable
25. ufw allow 80
26. ufw allow 22
  
