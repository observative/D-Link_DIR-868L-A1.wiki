  
Commands run from the router begin with 'root@host'.  
Commands run from inside Debian begin with 'root@chroot'.  
  
1. Install debootstrap. Open your terminal and enter the following pressing enter after each line:  
1.1. user@computer ~ $ `ssh root@remote_host_ip` (Enter your web administration password.)  
1.2. root@host:\~/\# `opkg install nano wget ca-certificates`  
1.3. root@host:\~/\# `opkg install debootstrap`  
1.4. root@host:\~/\# `nano /opt/bin/install-debian` Edit the script and change the MIRROR= site and codename. If you have armv7 device with hardware floating point support it is recommended to change ARCH=armel to ARCH=armhf. You can also edit root@host:\~/\# `nano /opt/etc/init.d/S99debian` script to make your storages available in debian; see comments in start function. After editing each script save settings with CTRL-O press ENTER and then CTRL-X to exit nano.  
1.5. root@host:\~/\# `reboot` Reboot to ensure the environment changes take.  
1.6. root@host:\~/\# `install-debian` Run the installation and wait (5-30 minutes).  
1.7. root@host:\~/\# `reboot`  
    
2. Configure debian  
Upon boot entware will start debian services.  
2.1. root@host:\~/\# `ln -s /opt/etc/init.d/S99debian /opt/bin/debian` Link S99debian to bin.  
2.2. root@host::\~/\# `touch /opt/debian/chroot-services.list`  
2.3. root@host:\~/\# `debian stop` We need to stop debian services to configuring debian.  
2.4. root@host:\~/\# `start-debian` Enter the chroot shell.  
2.5. root@chroot:\~/\# `passwd` Enter a password for the chroot.  
2.6. root@chroot:\~/\# `apt update` Update the debian packages.  
2.7. root@chroot:\~/\# `apt-get install locales` Install locals for your country.  
2.8. root@chroot:\~/\# `dpkg-reconfigure tzdata` Configure the time zone.  
EXAMPLE: America/Los Angeles  
2.9. root@chroot:\~/\# `dpkg-reconfigure locales` Configure the locales.  
NOTE: Select only your country\/language, or it will take a long time to download all the locals. SPACE to select, TAB to navigate, ENTER to continue.  
2.10. root@chroot:\~/\# `exit` We're finished configuring the debian chroot, exit the shell.  
2.11. root@host:\~/\# `cd /opt`  
2.12. root@host:\~/\# `tar -cvzf debian_clean.tgz debian` Make A Backup!!!
NOTE: Copy the backup to your archive, its a lot faster and bandwidth friendly to reload something you know works.  
2.13. root@host:\~/\# `reboot` Now you have a full running Debian distro running on your router.  
  
3. Chroot-Debian usage.   
root@host:\~/\# `debian start`  
root@host:\~/\# `debian stop`  
root@host:\~/\# `debian restart`  
root@host:\~/\# `debian status`  
root@host:\~/\# `start-debian` Enter debian chroot terminal shell.  
root@host:\~/\# root@host:/\# `echo 'service_file_name' > /opt/debian/chroot-services.list` Add new service names from /opt/debian/etc/init.d/ to /opt/debian/chroot-services.list.  
root@chroot:\~/\# `apt-get install (name-of-package)` Install any package from [here](https://packages.debian.org/stable/allpackages).  
root@chroot:/~/\# `exit` To exit debian chroot just type exit.  
    
4. Backup and Restore Chroot-Debian.  
After installing a lot of packages, it's better to make a backup, if something goes wrong just restore it without reconfigure all off your work. It's very important to unmount external folder before backing up debian, if not - all content from that directory will be included in archive and may become huge...  
4.1. Stop debian and unmount external folder  
root@host:\~/\# `debian stop`  
4.2. BackUp debian  
root@host:\~/\# `cd /opt`  
root@host:\~/\# `tar -cvzf ./chosen_debian_name.tgz ./debian/`  
4.3. Restore debian when needed  
root@host:\~/\# `cd /opt`  
root@host:\~/\# `tar -xvzf ./chosen_debian_name.tgz`  
  
5. HOW TO UNINSTALL DEBIAN  
It's very important to unmount external folder before removing debian, if not - all content from that directory will be deleted: movies, music files, photos...  
5.1 - Stop debian and unmount external folder  
root@host:\~/\# `debian stop`  
root@host:\~/\# `/opt/etc/init.d/S99debian stop`  
5.2 - Remove entire debian directory  
root@host:\~/\# `rm -r /opt/debian`  
5.3 - Remove startup script  
root@host:\~/\# `rm /opt/etc/init.d/S99debian`  
root@host:\~/\# `rm /opt/bin/debian`  
5.4 - Reboot router  
root@host:\~/\# `reboot`  
    
**References**  
[Debian chroot](https://wiki.debian.org/chroot)  
[Debian debootstrap](https://wiki.debian.org/Debootstrap)  
[Install Debian using debootstrap](https://www.linuxquestions.org/questions/debian-26/how-to-install-debian-using-debootstrap-4175465295/)  
[Entware debootstrap](https://github.com/Entware-for-kernel-3x/Entware-ng-3x/wiki/Installing-Debian-chroot-environment)  
[Bash] S99debian script with multiple external folders - [Pastebin.com](https://pastebin.com/9PLJjMms)  
[How to Install Debian Stretch ARM in Entware](https://www.hqt.ro/how-to-install-debian-stretch-arm/)  
[Securing Debian HowTos](https://www.debian.org/doc/manuals/securing-debian-howto/ap-chroot-ssh-env.en.html)  
[Synology debian chroot](http://www.courville.org/home/synology-debian-chroot) with lots of howtos!  
  
[Next --> Cloud Server](https://github.com/observative/D-Link_DIR-868L-A1/wiki/Cloud-Server)  