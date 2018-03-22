1. [How to Install Debian Jessie - Arm](https://www.hqt.ro/how-to-install-debian-jessie-arm/): Download and extract prepared archive. Open a terminal and enter the following pressing enter after each line:  
1.1. $ `ssh root@remote_host` (enter your web administration password)  
1.2. # `opkg install nano findutils`  
1.2. # `cd /opt`  
1.3. # `wget -O debian_jessie8.9-arm_clean.tgz http://goo.gl/MZHjgv`  
1.4. # `tar -xvzf ./debian_jessie8.9-arm_clean.tgz`  
1.5. Create a Startup-Script by copy and pasting all of the following lines at one time into the terminal:  
cat >> /opt/etc/init.d/S99debian << 'EOF'  
#!/bin/sh  
PATH=/opt/bin:/opt/sbin:/sbin:/bin:/usr/sbin:/usr/bin  
\# Folder with Debian Jessie  
CHROOT_DIR=/tmp/mnt/sda1/optware/debian  
\# Some folder outside of sandbox,  
\# will be mounted to /mnt folder in Debian  
\# Uncommented "EXT_DIR=" line if you need to  
\# mount a folder inside debian (remove #)  
\# EXT_DIR=/tmp/mnt/sda1/Media/  
CHROOT_SERVICES_LIST=/opt/etc/chroot-services.list  
if [ ! -e "$CHROOT_SERVICES_LIST" ]; then  
echo "Please, define Debian services to start in  
$CHROOT_SERVICES_LIST first!"  
echo "One service per line. Hint: this is a script names from  
Debian's /etc/init.d/"  
exit 1  
fi  
MountedDirCount="$(mount | grep $CHROOT_DIR | wc -l)"  
start() {  
if [ $MountedDirCount -gt 0 ]; then  
echo "Chroot'ed services seems to be already started,  
exiting..."  
exit 1  
fi  
echo "Starting chroot'ed Debian services..."  
for dir in dev proc sys; do  
mount -o bind /$dir $CHROOT_DIR/$dir  
done  
[ -z "$EXT_DIR" ] || mount -o bind $EXT_DIR $CHROOT_DIR/mnt  
for item in $(cat $CHROOT_SERVICES_LIST); do  
chroot $CHROOT_DIR /etc/init.d/$item start  
done  
}  
stop() {  
if [ $MountedDirCount -eq 0 ]; then  
echo "Chroot'ed services seems to be already stopped,  
exiting..."  
exit 1  
fi  
echo "Stopping chroot'ed Debian services..."  
for item in $(cat $CHROOT_SERVICES_LIST); do  
chroot $CHROOT_DIR /etc/init.d/$item stop  
sleep 2  
done  
umount /opt/debian/dev/pts  
mount | grep $CHROOT_DIR | awk '{print $3}' | xargs umount -l  
}  
restart() {  
if [ $MountedDirCount -eq 0 ]; then  
echo "Chroot'ed services seems to be already stopped"  
start  
else  
echo "Stopping chroot'ed Debian services..."  
for item in $(cat $CHROOT_SERVICES_LIST); do  
chroot $CHROOT_DIR /etc/init.d/$item stop  
sleep 2  
done  
mount | grep $CHROOT_DIR | awk '{print $3}' | xargs umount -l  
echo "Restarting chroot'ed Debian services..."  
for dir in dev proc sys; do  
mount -o bind /$dir $CHROOT_DIR/$dir  
done  
[ -z "$EXT_DIR" ] || mount -o bind $EXT_DIR $CHROOT_DIR/mnt  
for item in $(cat $CHROOT_SERVICES_LIST); do  
chroot $CHROOT_DIR /etc/init.d/$item start  
done  
fi  
}  
enter() {  
[ -z "$EXT_DIR" ] || mount -o bind $EXT_DIR $CHROOT_DIR/mnt  
mount -o bind /dev/ /opt/debian/dev/  
mount -o bind /dev/pts /opt/debian/dev/pts  
mount -o bind /proc/ /opt/debian/proc/  
mount -o bind /sys/ /opt/debian/sys/  
chroot /opt/debian /bin/bash  
}  
status() {  
if [ $MountedDirCount -gt 0 ]; then  
echo "Chroot'ed services running..."  
else  
echo "Chroot'ed services not running!"  
fi  
}  
case "$1" in  
start)  
start  
;;  
stop)  
stop  
;;  
restart)  
restart  
;;  
enter)  
enter  
;;  
status) status  
;;  
*)  
echo "Usage: (start|stop|restart|enter|status)"  
exit 1  
;;  
esac  
echo Done.  
exit 0  
EOF  
1.5. Make script executable  
`chmod 755 /opt/etc/init.d/S99debian`  
  
[NSLU2-Linux - Debian / BuildImage](http://www.nslu2-linux.org/wiki/pmwiki.php?pagename=Debian/BuildImage)  
[How to Mount Samba Shares inside Chrooted Debian](https://www.hqt.ro/how-to-mount-samba-shares-inside-chrooted-debian/)  
  
[Next --> Git Server](https://github.com/observative/D-Link_DIR-868L-A1/wiki/GIT-Server)  