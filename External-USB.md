1. Partition the USB drive.  
1.1. optware ext4 2GB  
1.2. swap linux_swap 2GB  
1.3. data ext4 remainder-2GB  
1.4. jffs ext4 2GB  
2. Attach USB to Router  
3. Mount Router Partitions  
3.1.  
4. LUKS  
4.1. [LUKS on AsusWRT/Entware/armv7](https://www.snbforums.com/threads/usb-disk-encryption-on-asuswrt-merlin.31586/) for armv7.  
4.2. [LUKS on Tomato/Optware/armv7](http://forums.zyxmon.org/viewtopic.php?f=5&t=5386).  
4.3. [LUKS on OpenWRT/Optware/mipsel](https://wiki.openwrt.org/doc/howto/disk.encryption).  
4.4. [LUKS on AusuWRT/Optware/armv7](https://github.com/RMerl/asuswrt-merlin/wiki/LUKS-Encrypted-USB-Drive-HOWTO).  
  
3. JFFS  
3.1 In addition to USB formatting you need to set up [JFFS](https://www.dd-wrt.com/wiki/index.php/Jffs).  
  