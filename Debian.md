1. Install debootstrap. Open a terminal and enter the following pressing enter after each line:  
1.1. user@computer ~ $ `ssh root@remote_host_ip` (Enter your web administration password.)  
1.2. root@host:\~/\# `opkg install coreutils-chroot nano`  
1.3. root@host:\~/\# `opkg install debootstrap`  
1.4. root@host:/opt# `cd /opt`  
1.5. root@host:/opt# `wget -c -O debian_stretch-9.2-armhf_clean.tgz goo.gl/f5WGGt`  
1.6. root@host:/opt# `tar -xvzf ./debian_stretch-9.2-armhf_clean.tgz`  
1.7. root@host:/opt# `cd /opt/etc/init.d`  
1.8. root@host:/opt/etc/init.d# `wget -c -O S99debian https://raw.githubusercontent.com/observative/D-Link_DIR-868L-A1/master/Debian/S99debian`  
1.9. root@host:/opt/etc/init.d# `chmod 755 /opt/etc/init.d/S99debian`  
In this script is a path EXT_DIR to your external media folder which will be mounted in debian as /mnt, default is /mnt/sda1/Media/ (must be a single folder not the whole partition), don't forget to uncomment if is used, inside Debian, EXT_DIR /mnt/sda1/Media/ will become /mnt (Ex. you need to set Transmission download path to /mnt/transmission or a new library in Plex Media Server path to /mnt)  
If your disk has a label change sda1 from CHROOT_DIR with your disk label, modify the script to match your settings with a text editor, use this command: root@host:/\# `nano /opt/etc/init.d/S99debian`  
1.10. root@host:/opt/etc/init.d# `ln -s /opt/etc/init.d/S99debian /opt/bin/debian`  
1.11. root@host:/opt/etc/init.d# `touch /opt/etc/chroot-services.list`  
1.12. NOTE: Don't forget to add new service names from /opt/debian/etc/init.d/ to /opt/etc/chroot-services.list  
EXAMPLE: root@host:/\# `echo 'ssh' > /opt/etc/chroot-services.list`  
1.13. root@host:/\# `cp /etc/hosts /opt/debian/etc/`  

1.13. root@host:/opt/etc/init.d# `reboot`  
  
2. Configure debian  
2.1. root@host:\~/\# `debian enter`  
1.2. Run update to see if some recent packages are available.  
root@chroot:\~/\# `apt update && apt upgrade -y`  
2.3. Set your country time zone.  
root@chroot:\~/\# `dpkg-reconfigure tzdata`  
2.4. Install some packages, ex. wget.  
root@chroot:\~/\# `apt install wget`  
2.5. Now you have a full Debian distro and may install any package from [here](https://packages.debian.org/stable/allpackages)  
root@chroot:\~/\# 
2.5. To exit chrooted debian just type exit.  
root@chroot:\~/\# `exit`  
2.6. root@host:\~/\# `reboot`  
  
3. Chroot-Debian usage.  
Now when you want to start or stop installed services in debian you can type the following into the ssh terminal:  
\# `debian start`  
\# `debian stop`  
\# `debian restart`  
\# `debian enter`  
\# `debian status`  
  
4. Backup and Restore Chroot-Debian.  
After installing a lot of packages, it's better to make a backup, if something goes wrong just restore it without reconfigure all off your work. It's very important to unmount external folder before backing up debian, if not - all content from that directory will be included in archive and may become huge...  
4.1. Stop debian and unmount external folder  
\# `debian stop`  
4.2. BackUp debian  
\# `cd /opt`  
\# `tar -cvzf ./chosen_debian_name.tgz ./debian/`  
4.3. Restore debian when needed  
\# `cd /opt`  
\# `tar -xvzf ./chosen_debian_name.tgz`  
  
5. HOW TO UNINSTALL DEBIAN  
It's very important to unmount external folder before removing debian, if not - all content from that directory will be deleted: movies, music files, photos...  
5.1 - Stop debian and unmount external folder  
\# `debian stop`  
\# `/opt/etc/init.d/S99debian stop`  
5.2 - Remove entire debian directory  
\# `rm -r /opt/debian`  
5.3 - Remove startup script  
\# `rm /opt/etc/init.d/S99debian`  
\# `rm /opt/bin/debian`  
5.4 - Reboot router  
\# `reboot`  
    
**References**  
[Debian chroot](https://wiki.debian.org/chroot)  
[Debian debootstrap](https://wiki.debian.org/Debootstrap)  
[How to Install Debian Stretch ARM in Entware](https://www.hqt.ro/how-to-install-debian-stretch-arm/)  
[Entware debootstrap debian environment](https://github.com/Entware-for-kernel-3x/Entware-ng-3x/wiki/Installing-Debian-chroot-environment)  
[DontBeAPadavan chroot-debian](https://github.com/DontBeAPadavan/chroot-debian)  
[Synology Debian chroot](http://www.courville.org/home/synology-debian-chroot)  
[Install Debian using debootstrap](https://www.linuxquestions.org/questions/debian-26/how-to-install-debian-using-debootstrap-4175465295/)  
[How to Mount Samba Shares inside Chrooted Debian](https://www.hqt.ro/how-to-mount-samba-shares-inside-chrooted-debian/)  
  
[Next --> Git Server](https://github.com/observative/D-Link_DIR-868L-A1/wiki/GIT-Server)  