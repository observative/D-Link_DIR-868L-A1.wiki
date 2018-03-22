1. [How to Install Debian Jessie - Arm](https://www.hqt.ro/how-to-install-debian-jessie-arm/): Download and extract prepared archive. Open a terminal and enter the following pressing enter after each line:  
1.1. $ `ssh root@remote_host` (enter your web administration password)  
1.2. # `opkg install nano findutils`  
1.2. # `cd /opt`  
1.3. # `wget -O debian_jessie8.9-arm_clean.tgz http://goo.gl/MZHjgv`  
1.4. # `tar -xvzf ./debian_jessie8.9-arm_clean.tgz`  
1.5. # `cd /opt/etc/init.d`  
1.6. # `wget https://github.com/observative/D-Link_DIR-868L-A1/raw/master/Debian/S99debian`  
NOTE: You might need to edit the above file. Look at the [code](https://github.com/observative/D-Link_DIR-868L-A1/blob/master/Debian/S99debian) and determine if EXT_DIR and CHROOT_DIR are correct for your router's paths. You can find your router paths on the router's Web Services-->USB page. To modify the script enter the following into the ssh terminal: `nano /opt/etc/init.d/S99debian`. After editing EXT_DIR and CHROOT_DIR, save settings with CTRL-O, press ENTER and exit nano with CTRL-X.  
1.5. # `chmod 755 /opt/etc/init.d/S99debian`  
  
[NSLU2-Linux - Debian / BuildImage](http://www.nslu2-linux.org/wiki/pmwiki.php?pagename=Debian/BuildImage)  
[How to Mount Samba Shares inside Chrooted Debian](https://www.hqt.ro/how-to-mount-samba-shares-inside-chrooted-debian/)  
  
[Next --> Git Server](https://github.com/observative/D-Link_DIR-868L-A1/wiki/GIT-Server)  