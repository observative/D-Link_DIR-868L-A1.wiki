This page needs some work...  
  

3. JFFS  
3.1 In addition to USB formatting you need to set up [JFFS](https://www.dd-wrt.com/wiki/index.php/Jffs).  
  
4. LUKS  
4.1. [LUKS on AsusWRT/Entware/armv7](https://www.snbforums.com/threads/usb-disk-encryption-on-asuswrt-merlin.31586/) for armv7.  
4.2. [LUKS on Tomato/Optware/armv7](http://forums.zyxmon.org/viewtopic.php?f=5&t=5386).  
4.3. [LUKS on OpenWRT/Optware/mipsel](https://wiki.openwrt.org/doc/howto/disk.encryption).  
4.4. [LUKS on AusuWRT/Optware/armv7](https://github.com/RMerl/asuswrt-merlin/wiki/LUKS-Encrypted-USB-Drive-HOWTO).  
  
5. NAS  
5.1. [Partition and Format your USB drive](https://www.dd-wrt.com/wiki/index.php/USB_storage#Step_1_-_Partition_and_format_your_USB_drive)  
5.2. [Creating a DD-WRT NAS](https://www.bestbackups.com/dd-wrt-nas/)  
5.2.1. Plug your USB storage device into your router.  
       NOTE: The router can be on or off when you do this - if it’s off, turn on before step 2.
5.2.2. Type the router's IP address into your browser’s address bar.  
       NOTE: To find the IP; Open your computer’s command prompt, then type ipconfig. The IP is the Gateway address.  
5.2.3. Navigate to ‘Services’ tab and select ‘USB’ tab.  
5.2.3.1. Click enable 'USB Storage Support’, ‘Automatic Drive Mount‘ and ‘Core USB Support’.  
5.2.3.2. Click ‘Apply Settings’ for this to take effect.  
         NOTE: If you see some info about your storage device appear in the ‘Disk Info’ section, everything’s going well. If not, restart your router, reload the page, and repeat steps 5.2.3.  
5.2.4. Navigate to the ‘NAS’ tab.  
5.2.4.1. Enable 'SAMBA', enter a Server String (a name to identify the device by), and add your Workgroup.  
         NOTE: If you’re a Linux Mint user,  navigate to the /etc/samba/smb.config file, where you’ll find the ‘workgroup = WORKGROUP’ line.  
5.2.4.2. Scroll down the ’NAS’ tab to ‘File Sharing’, and click ‘Add share’.  
5.2.4.3. Click the ‘Path’ drop-down menu, pick a device partition or storage device, and name it.  
5.2.4.4. Set your access permissions by checking ‘Public’ if you want all network devices to be able to use the device, and (if so) deciding whether you want to grant Read Only or Read/Write access to other users. 
If you’d prefer to only allow selected users to view/edit files, click ‘Add User’ and fill in their details - making sure that ‘Samba’ is checked for all of them.  
5.2.4.5. Click ‘Apply Settings’.  
NOTE: Once this has been done, and after a few minutes for your router to update, you’ll be able to access your NAS over your Network.  
  
6. Automounting a SAMBA NAS from Linux Mint.  
6.1. [HowTo: Auto Mounting SAMBA Shares Using AutoFS](https://forums.linuxmint.com/viewtopic.php?f=42&t=144997)  
