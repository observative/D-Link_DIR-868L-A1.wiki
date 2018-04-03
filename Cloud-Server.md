A Cloud Server allows you to easily view & sync, contacts, calendars, bookmarks, photos, files, notes and more across all your devices and enables basic editing on the web.  
  
[Installation](https://www.jurisic.org/index.php?post/2017/02/11/How-to-up-Nextcloud-11-server-on-Debian-8-Jessie-in-10-min)  
1. Add the Nextcloud repository to the /etc/apt/sources.d/nextcloud.list:  
`echo 'deb http://apt.jurisic.org/debian/ jessie main contrib non-free' >> /etc/apt/sources.list.d/nextcloud.list`  
2. Install release key of Nextcloud repository:  
`wget -q http://apt.jurisic.org/Release.key -O- | apt-key add -`  
3. And run apt-get update to download the list of packages.  
`apt-get update`  
4. Install PostgreSQL with:  
`apt-get install postgresql`  
5. The next step is to create a PostgreSQL database for nextcloud. Login to PostgreSQL on the commandline by running this command:  
`su - postgres`  
`psql`  
6. Enter the following commands to create a database user with the name "nextuser" and a database name "nextcloud". Replace the word "StorngPasswordHere" with your own password in the commands.  
`CREATE DATABASE nextcloud;`  
`CREATE USER nextuser WITH PASSWORD 'StorngPasswordHere';`  
`GRANT ALL PRIVILEGES ON DATABASE nextcloud to nextuser;`  
7. Install Nextcloud server with:  
`apt-get install nextcloud-server`  
8. When the shell is finished, proceed by opening your web browser and navigating to:  
`http://[YOURIP]/nextcloud`  
9. Create an Administrator account by entering a _Username_ and _Password_.  
10. Click on the Storage and Database pulldown. Select PostgreSQL and, entering the details of the database you created above:  
- Username: nextuser  
- Password: The password that you have chosen for the database.  
- Database name: nextcloud  
- Host name: localhost  
Then click on the button to finish the installation. You want to get greeted with a welcome screen in your language.  
11. The default installation of Nextcloud is not secured by SSL. To enable SSL on your web server, run these commands:  
`a2enmod ssl`  
`a2ensite default-ssl`  
`service apache2 restart`  
Now you can access the web interface with https://[YOURIP]/nextcloud. You probably want to get a warning. SSL certificate eg from Startssl (or check LetsEncrypt).  
  
[NextCloud](https://nextcloud.com/) - [Nextcloud Android App](https://play.google.com/store/apps/details?id=com.nextcloud.client)  
[Nextcloud Debian Repository](https://www.jurisic.org/index.php?post/2017/02/11/How-to-up-Nextcloud-11-server-on-Debian-8-Jessie-in-10-min)  
[Nextcloud Server Apis](https://apps.nextcloud.com/apps)  
[Nextcloud Notes Api](https://github.com/nextcloud/notes)  
[Nextcloud Notes Android App](https://play.google.com/store/apps/details?id=it.niedermann.owncloud.notes)  
[Nextcloud QownNotes Api](https://apps.nextcloud.com/apps/qownnotesapi)  
[Nextcloud QownNotes Cli](http://www.qownnotes.org)  
[Passman](https://passman.cc/) - [Passman Android App](https://play.google.com/store/apps/details?id=es.wolfi.app.passman.alpha)  
[Passman Github](https://github.com/nextcloud/passman) - [Passman Installation](https://github.com/nextcloud/passman/wiki/Installation)  
[Nextcloud Mail](https://github.com/nextcloud/mail#readme)  
[Nextcloud Talk](https://nextcloud.com/talk/)  
  
[Next --> GIT Server](https://github.com/observative/D-Link_DIR-868L-A1/wiki/GIT-Server)  