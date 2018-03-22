This page needs some work...  
  
1. Make sure your [External USB](https://github.com/observative/D-Link_DIR-868L-A1/wiki/External-USB) is connected to the router.  
2. [Creating a DD-WRT NAS](https://www.bestbackups.com/dd-wrt-nas/)  
2.1. Navigate to the ‘NAS’ tab.  
2.2. Enable 'SAMBA', enter a Server String (a name to identify the device by), and add your Workgroup.  
2.3. Scroll down the ’NAS’ tab to ‘File Sharing’, and click ‘Add share’.  
2.4. Click the ‘Path’ drop-down menu, pick a device partition or storage device, and name it.  
2.5. Set your access permissions by checking ‘Public’ if you want all network devices to be able to use the device, and (if so) deciding whether you want to grant Read Only or Read/Write access to other users.  
2.6. If you’d prefer to only allow selected users to view/edit files, click ‘Add User’ and fill in their details - making sure that ‘Samba’ is checked for all of them.  
2.7. Click ‘Apply Settings’.  
NOTE: Once this has been done, and after a few minutes for your router to update, you’ll be able to access your NAS over your Network.  
![Example NAS settings](https://raw.githubusercontent.com/observative/D-Link_DIR-868L-A1/master/images/DD-WRT_NAS-Samba-Shares.png)
3. Automounting a SAMBA NAS from Linux Mint.  
3.1. [HowTo: Auto Mounting SAMBA Shares Using AutoFS](https://forums.linuxmint.com/viewtopic.php?f=42&t=144997)  
  
[Next --> Entware](https://github.com/observative/D-Link_DIR-868L-A1/wiki/Entware)  