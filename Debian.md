1. Install debootstrap. Open a terminal and enter the following pressing enter after each line:  
1.1. $ `ssh root@remote_host_ip` (Enter your web administration password.)  
1.2. # `opkg install busybox ar coreutils-chroot coreutils-readlink xz`.  
1.2. # `opkg install debootstrap`.  
  
1.3. # `wget -c -O debian_stretch-9.2-armhf_clean.tgz goo.gl/f5WGGt`.  
1.4. # `tar -xvzf ./debian_stretch-9.2-armhf_clean.tgz`.  
1.6. # `wget -c -O S99debian https://raw.githubusercontent.com/observative/D-Link_DIR-868L-A1/master/Debian/S99debian`.  
1.7. # `chmod 755 /opt/etc/init.d/S99debian`.  
1.10. # `ln -s /opt/etc/init.d/S99debian /opt/bin/debian`.  
1.9. # `touch /opt/etc/chroot-services.list`  
2.12. NOTE: Don't forget to add new service names from /opt/debian/etc/init.d/ to /opt/etc/chroot-services.list  
EXAMPLE: # `echo 'ssh' > /opt/etc/chroot-services.list`  
2.14. # `debian enter`  
2.15. Run update to see if some recent packages are available.  
\# `apt update && apt upgrade -y`  
2.16. Set your country time zone.  
\# `dpkg-reconfigure tzdata`  
2.17. Install some packages, ex. wget.  
\# `apt install wget`  
Now you have a full Debian distro and may install any package from [here](https://packages.debian.org/stable/allpackages)  
2.18. To exit chrooted debian just type exit.  
\# `exit`  
  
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