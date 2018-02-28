Welcome to the D-Link_DIR-868L-A1 wiki!  
DISCLAIMER: I am not responsible for anything that happens if you chose to follow this wiki guide. If you do follow this guide you do so at you and your equipments own risk.  
  
This is a work in progress until this message is removed.  
  
In order to flash the router you need a serial connection to it. This is not standard and requires soldering three wires to JP1 inside the router. This works for both the D-Link and Optimum REV A.  
  
1. Software for flashing D-Link DIR-868L  
1.2. D-Link current OEM Firmware [DIR868LA1-REVA-FIRMWARE-X.XXX.zip](http://support.dlink.com/ProductInfo.aspx?m=DIR-868L)  
1.3. DD-WRT Quarkysg's current [factory-to-ddwrt.bin](https://app.box.com/s/b4v1s342ef2dpd52j02lqtuzi1oiipco/folder/42086693204)  
1.4. DD-WRT Quarykysg's current [ddwrt-webflash-dir868-880-rXXXXXXa-patched.bin](https://app.box.com/s/b4v1s342ef2dpd52j02lqtuzi1oiipco)  
1.5. [PuTTY: a free SSH and Telnet client](https://www.chiark.greenend.org.uk/~sgtatham/putty/)  
1.5.1. [PuTTY for Linux Mint](https://community.linuxmint.com/software/view/putty)  
1.6. [tftp: Trivial File Transfer Protocol](https://en.wikipedia.org/wiki/Trivial_File_Transfer_Protocol)  
1.6.1. [tftp for Linux Mint](https://community.linuxmint.com/software/view/tftp)  

2. Hardware for flashing D-Link DIR-868L  
2.1. [Arduino Uno (REV3) as USB to serial cable](https://wiki.openwrt.org/doc/hardware/port.serial.cables)  
2.2. [Terminal software and USB Port Permissions](https://wiki.openwrt.org/doc/hardware/port.serial)  
  
3. Flavors for flashing D-Link DIR-868L  
3.1. [DD-WRT Wiki](https://www.dd-wrt.com/wiki/index.php/D-Link_DIR-868L)  
3.1.1. [DLink DIR-868L with optimum firmware](https://www.dd-wrt.com/phpBB2/viewtopic.php?p=951601)  
3.1.2. [D'link DIR-868L Optimum, Need help with flashing.](https://www.dd-wrt.com/phpBB2/viewtopic.php?p=922535)  
3.1.3. [Quarkysg's New Build for D-Link DIR-868L Rev A](https://www.dd-wrt.com/phpBB2/viewtopic.php?t=311166&postdays=0&postorder=asc&start=0)  
3.2. [Tomato by Shibby](https://klseet.com/242-tomato/tomato-d-link/337-d-link-dir-868l-a1-flash-to-tomato-by-shibby)  
3.3. [AdvancedTomato](https://advancedtomato.com/downloads/router/dir868l)  
  
4. HowTo flash D-Link 868L  
4.1. [DD-WRT TFTP Flashing](https://www.dd-wrt.com/wiki/index.php/Recover_from_a_Bad_Flash#Recovering_with_TFTP)  
4.2. [Serial Console: PuTTY](https://wiki.openwrt.org/doc/hardware/port.serial)  
4.3. [Serial Recovery: TFTP](https://www.dd-wrt.com/wiki/index.php/Serial_Recovery)  
4.4. [CFE [OpenWrt Wiki]](https://wiki.openwrt.org/doc/techref/bootloader/cfe)  
  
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
