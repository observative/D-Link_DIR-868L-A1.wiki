1. Install debootstrap. Open a terminal and enter the following pressing enter after each line:  
1.1. $ `ssh root@remote_host_ip` (Enter your web administration password.)  
1.2. # `opkg install nano`  
1.3. # `opkg install debootstrap`  
  
2. Install Chroot-Debian. Edit /opt/bin/install-debian script. Use the direction keys to navigate and CTRL+SHIFT+C and CTRL+SHIFT+V to copy and paste.  
2.1. Enter the following into the ssh terminal: `nano /opt/bin/install-debian`.  
2.2. Change `ARCH=armel` to `ARCH=armhf`.  
2.3. Change the codename to `DISTRO=stable`.  
2.4. Change the mirror to `MIRROR=https://mirrors.kernel.org/debian`.  
2.5. Change `/opt/sbin/debootstrap $VARIANT $INCLUDE --arch $ARCH $DISTRO $TARGET $MIRROR`  
to  
`/opt/sbin/debootstrap --arch $ARCH --foreign --include=openssh-server $DISTRO $TARGET $MIRROR`  
2.6. Use the After editing save settings with CTRL-O, press ENTER and exit nano with CTRL-X.  
  
3. Chroot-Debian usage.  
3.1. Backup and Restore Chroot-Debian.  
  
  
[Debian chroot](https://wiki.debian.org/chroot)  
[Debian debootstrap](https://wiki.debian.org/Debootstrap)  
[Installing Debian chroot with Entware](https://github.com/Entware-for-kernel-3x/Entware-ng-3x/wiki/Installing-Debian-chroot-environment)  
[Quick and easy bootstrap of Debian 8 (Jessie) for armhf](https://blog.lazy-evaluation.net/posts/linux/debian-armhf-bootstrap.html)  
  
1. [How to Install Debian Jessie - Arm](https://www.hqt.ro/how-to-install-debian-jessie-arm/): Download and extract prepared archive.
  
1.5. # `cd /opt/etc/init.d`  
1.6. # `wget https://github.com/observative/D-Link_DIR-868L-A1/raw/master/Debian/S99debian`  
NOTE: You might need to edit the above file. Look at the [code](https://github.com/observative/D-Link_DIR-868L-A1/blob/master/Debian/S99debian) and determine if EXT_DIR and CHROOT_DIR are correct for your router's paths. You can find your router paths on the router's Web Services-->USB page. To modify the script enter the following into the ssh terminal: `nano /opt/etc/init.d/S99debian`. After editing EXT_DIR and CHROOT_DIR, save settings with CTRL-O, press ENTER and exit nano with CTRL-X.  
1.6. You can also edit /opt/etc/init.d/S99debian script and make your storages available to debian environment as is supposed in comments in start function.   
1.7. # `chmod 755 /opt/etc/init.d/S99debian`  
1.8. # `touch /opt/etc/chroot-services.list`  
1.9. # `ln -s /opt/etc/init.d/S99debian /opt/bin/debian`  
Now when you want to start or stop installed services in debian you can type the following into the ssh terminal:  
\# `debian start`  
\# `debian stop`  
\# `debian restart`  
\# `debian enter`  
\# `debian status`  
NOTE: don't forget to add new service names from /opt/debian/etc/init.d/ to /opt/etc/chroot-services.list  
2. Enter chrooted debian: the terminal username will change from root@ to admin@  
2.1. # `debian enter`  
2.2. Run update to see if some recent packages are available.  
\# `apt update && apt upgrade -y`  
2.3. Set your country time zone.  
\# `dpkg-reconfigure tzdata`  
2.4. Install some packages, ex. wget.  
\# `apt install wget`  
Now you have a full Debian distro and may install any package from [here](https://packages.debian.org/stable/allpackages)  
2.5. To exit chrooted debian just type exit.  
\# `exit`  
    
HOW TO UNINSTALL DEBIAN  
  
It's very important to unmount external folder before removing debian, if not - all content from that directory will be deleted: movies, music files, photos...  
  
1 - Stop debian and unmount external folder  
\# `debian stop`  
\# `/opt/etc/init.d/S99debian stop`  
2 - Remove entire debian directory  
\# `rm -r /opt/debian`  
3 - Remove startup script  
\# `rm /opt/etc/init.d/S99debian`  
\# `rm /opt/bin/debian`  
4 - Reboot router  
\# `reboot`  
  
HOW TO BACKUP-RESTORE DEBIAN  
  
After installing a lot of packages, it's better to make a backup, if something goes wrong just restore it without reconfigure all off your work.  
  
   It's very important to unmount external folder before backing up debian, if not - all content from that directory will be included in archive and may become huge...  
  
1. Stop debian and unmount external folder  
\# `debian stop`  
2. BackUp debian  
\# `cd /opt`  
\# `tar -cvzf ./chosen_debian_name.tgz ./debian/`  
3. Restore debian when needed  
\# `cd /opt`  
\# `tar -xvzf ./chosen_debian_name.tgz`  
  
[NSLU2-Linux - Debian / BuildImage](http://www.nslu2-linux.org/wiki/pmwiki.php?pagename=Debian/BuildImage)  
[How to Mount Samba Shares inside Chrooted Debian](https://www.hqt.ro/how-to-mount-samba-shares-inside-chrooted-debian/)  
  
[Next --> Git Server](https://github.com/observative/D-Link_DIR-868L-A1/wiki/GIT-Server)  