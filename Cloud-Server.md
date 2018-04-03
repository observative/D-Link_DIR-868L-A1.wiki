A Cloud Server allows you to easily view & sync, contacts, calendars, bookmarks, photos, files, notes and more across all your devices and enables basic editing on the web.  
  
[NextCloud](https://nextcloud.com/)  
[Nextcloud Apps](https://apps.nextcloud.com/apps)  
[NextCloud Android](https://play.google.com/store/apps/details?id=com.nextcloud.client)  
[Nextcloud Server on Debian](https://www.jurisic.org/index.php?post/2017/02/11/How-to-up-Nextcloud-11-server-on-Debian-8-Jessie-in-10-min)  
[QownNotes Client](http://www.qownnotes.org/installation#Linux)  
  
1. Add Nextcloud Repository
2. Add the Nextcloud repository to the /etc/apt/sources.d/nextcloud.list
`echo 'deb http://apt.jurisic.org/debian/ jessie main contrib non-free' >> /etc/apt/sources.list.d/nextcloud.list`  
3. Install release key of Nextcloud repository:  
`wget -q http://apt.jurisic.org/Release.key -O- | apt-key add -`
4. And run apt-get update to download the list of packages.  
`apt-get update`  
  
[Next --> GIT Server](https://github.com/observative/D-Link_DIR-868L-A1/wiki/GIT-Server)  