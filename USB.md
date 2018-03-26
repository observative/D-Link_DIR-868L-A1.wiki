1. Partition the USB drive.  
1.1. optware ext4 2GB  
1.2. swap linux_swap 2GB  
1.3. data ext4 remainder-12GB  
1.4. media ext4 10GB  
1.5. jffs ext4 2GB  
2. Attach the external USB drive to the Router.  
2.1. Open the router's web page and navigate to Services-->USB  
2.2. Enable the following:  
2.2.1. Core USB Support  
2.2.2. USB Storage Support  
2.2.3. Automatic Drive Mount  
2.2.4. Apply Setting  
3. Mount Router Partitions  
3.1. "Mount this Partition to /jffs"  
3.1.1 Scroll down and locate your jffs partition.  
3.1.2. Copy the UUID of your jffs partition.  
3.1.3. Paste the UUID into the "Mount this Partition to /jffs" text box near the top of the page.  
3.2. "Mount this Partition to /opt"  
3.2.1. Scroll down and locate your opt partition.  
3.2.2. Copy the UUID of your opt partition.  
3.2.3. Paste the UUID into the "Mount this Partition to /opt" text box near the top of the page.  
3.3. Apply Setting.  
3.4. From Administration-->Management enable jffs internal flash support and then click "Apply Settings".  
4. LUKS  
4.1. [LUKS on AsusWRT/Entware/armv7](https://www.snbforums.com/threads/usb-disk-encryption-on-asuswrt-merlin.31586/) for armv7.  
4.2. [LUKS on Tomato/Optware/armv7](http://forums.zyxmon.org/viewtopic.php?f=5&t=5386).  
4.3. [LUKS on OpenWRT/Optware/mipsel](https://wiki.openwrt.org/doc/howto/disk.encryption).  
4.4. [LUKS on AusuWRT/Optware/armv7](https://github.com/RMerl/asuswrt-merlin/wiki/LUKS-Encrypted-USB-Drive-HOWTO).  
  
[Next --> NAS](https://github.com/observative/D-Link_DIR-868L-A1/wiki/NAS-Server)  