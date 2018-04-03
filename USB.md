  
1. Partition the USB drive. (WD 4TB recommended)  
1.1. optware ext4 100GB (label _blank_) OS stuff goes here. DON'T LABEL THIS PARTITION!  
1.2. swap linux_swap 2GB (label swap) Increase RAM.  
1.3. data ext4 remainder-12GB (label data) File storage.  
1.4. media ext4 10GB (label media) Buffer for movie streaming.  
1.5. jffs ext4 2GB (label jffs) Router configuration storage.  
  
2. Attach the external USB drive to the Router.  
2.1. Open the router's web page and navigate to Services-->USB  
2.2. Enable the following:  
2.2.1. Core USB Support  
2.2.2. USB Storage Support  
2.2.3. Automatic Drive Mount  
2.2.4. Save Settings  
2.2.5. Apply Setting  
2.2.6. Reboot the router.  
  
3. Mount Router Partitions  
3.1. "Mount this Partition to /jffs"  
3.1.1 Scroll down and locate your jffs partition.  
3.1.2. Copy the UUID of your jffs partition.  
3.1.3. Paste the UUID into the "Mount this Partition to /jffs" text box near the top of the page.  
3.2. "Mount this Partition to /opt"  
3.2.1. Scroll down and locate your opt partition.  
3.2.2. Copy the UUID of your opt partition.  
3.2.3. Paste the UUID into the "Mount this Partition to /opt" text box near the top of the page.  
3.3. Save Settings.  
3.4. Apply Setting.  
3.5. Reboot the router.  
  
4. Enable JFFS - The steps to enable JFFS through the router web page are very specific. To avoid having to reset and reprogram your router, it's smart to make a backup here of your settings. If you follow these steps exactly, it should not lock up. If successful make another backup with jffs settings included.  
4.1. On the router web page click on Administration.  
4.2. Scroll down until you see JFFS2 Support section.  
4.3. Click Enable JFFS.  
4.4. Click Save.  
4.5. Wait couple seconds, then click Apply.  
4.6. Wait again. Go back to the Enable JFFS section, and enable Clean JFFS.  
4.7. Do not click "Save". Click Apply instead.  
4.8. The router formats the available space.  
4.9 Wait till you get the web-GUI back, then disable "Clean JFFS" again.  
4.10. Click "Save".  
4.11. Reboot the router.  
  
5. LUKS  
5.1. [LUKS on AsusWRT/Entware/armv7](https://www.snbforums.com/threads/usb-disk-encryption-on-asuswrt-merlin.31586/) for armv7.  
5.2. [LUKS on Tomato/Optware/armv7](http://forums.zyxmon.org/viewtopic.php?f=5&t=5386).  
5.3. [LUKS on OpenWRT/Optware/mipsel](https://wiki.openwrt.org/doc/howto/disk.encryption).  
5.4. [LUKS on AusuWRT/Optware/armv7](https://github.com/RMerl/asuswrt-merlin/wiki/LUKS-Encrypted-USB-Drive-HOWTO).  
  
References  
[USB Storage](https://www.dd-wrt.com/wiki/index.php/USB_storage)  
  
[Next --> NAS](https://github.com/observative/D-Link_DIR-868L-A1/wiki/NAS-Server)  