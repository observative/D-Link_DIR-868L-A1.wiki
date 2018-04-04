A Cloud Server allows you to easily view & sync, contacts, calendars, bookmarks, photos, files, notes and more across all your devices and enables basic editing on the web.  
  
[How to Install Nextcloud on Debian 8 Jessie](https://www.jurisic.org/index.php?post/2017/02/11/How-to-up-Nextcloud-11-server-on-Debian-8-Jessie-in-10-min)  
1. Add the Nextcloud repository to the /etc/apt/sources.d/nextcloud.list:  
root@chroot:\~/\# `echo 'deb http://apt.jurisic.org/debian/ jessie main contrib non-free' >> /etc/apt/sources.list.d/nextcloud.list`  
2. Install release key of Nextcloud repository:  
root@chroot:\~/\# `wget -q http://apt.jurisic.org/Release.key -O- | apt-key add -`  
3. And run apt-get update to download the list of packages.  
root@chroot:\~/\# `apt-get update`  
4. Install PostgreSQL with:  
root@chroot:\~/\# `apt-get install postgresql`  
5. The next step is to create a PostgreSQL database for nextcloud. Login to PostgreSQL on the commandline by running this command:  
root@chroot:\~/\# `su - postgres`  
root@chroot:\~/\# `psql`  
6. Enter the following commands to create a database user with the name "nextuser" and a database name "nextcloud". Replace the word "StorngPasswordHere" with your own password in the commands.  
root@chroot:\~/\# `CREATE DATABASE nextcloud;`  
root@chroot:\~/\# `CREATE USER nextuser WITH PASSWORD 'StorngPasswordHere';`  
root@chroot:\~/\# `GRANT ALL PRIVILEGES ON DATABASE nextcloud to nextuser;`  
7. Install Nextcloud server with:  
root@chroot:\~/\# `apt-get install nextcloud-server`  
8. When the shell script is finished, proceed by opening your web browser and navigating to:  
`http://[YOURIP]/nextcloud`  
9. Create an Administrator account by entering a _Username_ and _Password_.  
10. Click the Storage and Database pulldown, select PostgreSQL and entering the details of the database you created above:  
- Username: nextuser  
- Password: The password that you have chosen for the database.  
- Database name: nextcloud  
- Host name: localhost  
Then click on the button to finish the installation. You want to get greeted with a welcome screen in your language.  
11. The default installation of Nextcloud is not secured by SSL. To enable SSL on your web server, run these commands:  
root@chroot:\~/\# `a2enmod ssl`  
root@chroot:\~/\# `a2ensite default-ssl`  
root@chroot:\~/\# `service apache2 restart`  
Now you can access the web interface with https://[YOURIP]/nextcloud. You probably want to get a warning. SSL certificate eg from Startssl (or check LetsEncrypt).  
12. root@host:\~/\# `echo 'service_file_name' > /opt/debian/chroot-services.list` Add new service names from /opt/debian/etc/init.d/ to /opt/debian/chroot-services.list.  
- service mysql start  
- service apache2 start  
  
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
26. root@host:\~/\# `echo 'service_file_name' > /opt/debian/chroot-services.list` Add new service names from /opt/debian/etc/init.d/ to /opt/debian/chroot-services.list.  
- service mysql start  
- service apache2 start  
  
**References**  
[Nextcloud](https://nextcloud.com): [Server](https://www.jurisic.org/index.php?post/2017/02/11/How-to-up-Nextcloud-11-server-on-Debian-8-Jessie-in-10-min), [Desktop](https://nextcloud.com/), [Android](https://play.google.com/store/apps/details?id=com.nextcloud.client), [Docs](https://nextcloud.com/support/)  
[Nextcloud Applications](https://apps.nextcloud.com/apps):  
[Notes](https://github.com/nextcloud/notes): [App](https://apps.nextcloud.com/apps/notes), [Server](https://apps.nextcloud.com/apps/qownnotesapi), [Desktop](http://www.qownnotes.org), [Android](https://play.google.com/store/apps/details?id=it.niedermann.owncloud.notes)  
[Passman](https://passman.cc/): [Server](https://github.com/nextcloud/passman), [Desktop](https://github.com/nextcloud/passman-webextension), [Android](https://github.com/nextcloud/passman-android),   
[Mail](https://github.com/nextcloud/mail#readme): [Server](https://apps.nextcloud.com/apps/mail), [Desktop](https://localhost/nextcloud), [Android]()  
[Nextcloud Talk](https://nextcloud.com/talk/): [Server](), [Desktop](), [Android]()  
  
[Next --> GIT](https://github.com/observative/D-Link_DIR-868L-A1/wiki/GIT)  