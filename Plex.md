[HowTo Install Plex Media Server](https://www.hqt.ro/plex-media-server-through-debian-arm/)  
1. Enter chroot debian with:  
root@host:\~/\# `debian enter`  
2. Update Debian  
root@chroot:\~/\# `apt update && apt upgrade -y`  
3.  Install necessary packages  
root@chroot:\~/\# `apt install wget zip bzip2 libexpat1 -y`  
4. Download and install Plex Media Server  
root@chroot:\~/\# `mkdir -p /apps && cd /apps`  
root@chroot:\/apps\# `wget -c -O PlexMediaServer-0.9.16.6.1993-5089475.tar.bz2 http://files.hqt.ro/plex/PlexMediaServer-0.9.16.6.1993-5089475.tar.bz2`  
root@chroot:\/apps\# `bzip2 -cd PlexMediaServer-0.9.16.6.1993-5089475.tar.bz2 | tar -xv`  
root@chroot:\/apps\# `mv ./PlexMediaServer-0.9.16.6.1993-5089475 ./plex && rm ./PlexMediaServer-0.9.16.6.1993-5089475.tar.bz2`  
5. Fix library path and start script  
root@chroot:\/apps\# `sed -i 's|ulimit.*|export PLEX_MEDIA_SERVER_APPLICATION_SUPPORT_DIR="/var/lib/plexmediaserver"\n&|g' /apps/plex/start.sh`  
root@chroot:\/apps\# `sed -i 's|.\/Plex\\ Media\\ Server|\/apps\/plex\/Plex\\ Media\\ Server|g' "/apps/plex/start.sh"`  
6. Fix permissions of lib files  
root@chroot:\apps\# `cd /apps/plex`  
root@chroot:\/apps/plex\# `find . -iname "*.so" -exec chmod 644 {} \;`  
root@chroot:\/apps/plex\# `find . -iname "*.so.*" -exec chmod 644 {} \;`  
7. Change directories and download startup script.  
root@chroot:\/etc/init.d\# `cd /etc/init.d | wget https://raw.githubusercontent.com/observative/D-Link_DIR-868L-A1/master/`  
8. Give right permission  
root@chroot:\/etc/init.d\# `chmod +x /etc/init.d/plexmediaserver`  
9. Exit Debian  
root@chroot:\/etc/init.d\# `exit`  
10. Add Plex to chrooted services list  
root@host:\~/\# `echo "" >>/opt/debian/chroot-services.list`  
root@host:\~/\# `echo "plexmediaserver" >>/opt/debian/chroot-services.list`  
root@host:\~/\# `chmod 755 /opt/debian/chroot-services.list`  
11. Start Plex from outside debian together with mounted external folder  
root@host:\~/\# `debian restart`  
12. Wait about 30 seconds then go to default router ip address and port :32400/web, like `http://192.168.1.1:32400/web` or `https://www.yourdomain.com:32400/web`  
![Need to replace this with repository sourced image.](https://www.hqt.ro/wp-content/uploads/plex-1.png)  
13. Create a new library and point to /mnt as path  
![Need to replace this with a repository sourced image.](https://www.hqt.ro/wp-content/uploads/plex-path.png)  
  
[How to Mount SAMBA shares inside Chrooted Debian](https://www.hqt.ro/how-to-mount-samba-shares-inside-chrooted-debian/)  
[Tautulli / PlexPy](https://community.wd.com/t/package-tautulli-plexpy-adds-monitoring-analytics-and-notifications-for-your-plex-server/217773/4), adds monitoring, analytics and notifications for your Plex server - Network Attached Storage  
  
[Next --> Surveillance](https://github.com/observative/D-Link_DIR-868L-A1/wiki/Surveillance)  