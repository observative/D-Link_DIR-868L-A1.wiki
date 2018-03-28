I've referenced dd-wrt's wiki entry "[Installing Entware](https://dd-wrt.com/wiki/index.php/Installing_Entware)" to make a DIR-868L-A1 specific set of steps.  
NOTE: Do NAS USB setup first! You have been warned.  

1. Open up a putty (SSH) terminal to the router. Type in the following commands:  
1.1. # `cd /opt (click enter)`  
1.2. # `wget http://bin.entware.net/armv7sf-k3.2/installer/generic.sh` (click enter)  
1.2. # `sh generic.sh` (click enter)  
1.3. # `opkg update` (click enter)  
1.4. # `opkg upgrade` (click enter)  
2. The final step is to add the following commands to the start-up script (Administration tab - then Commands). The sleep value can be adjusted, but 10 is long enough for most USB Harddrives/routers:  
2.1. Enter the following as multiple lines into the "Commands" text area:  
    `sleep 10`  
    `/opt/etc/init.d/rc.unslung start` (click "Save Startup")  
2.2. # `nano /opt/etc/profile`  
2.3. Change the following line: `CHECK_OPT_PATH=0` to `CHECK_OPT_PATH=1`  
NOTE: this is to check for sbin and bin in path.  
2.4. Reboot the router from Administration-->Management.  
    
3. You are now ready to install any Entware packages you want. View [Package List](http://bin.entware.net/mipselsf-k3.4/Packages.html)  
3.1. # `opkg update` (click enter)  
3.2. # `opkg install (name of package)` (click enter)  
3.3. # `opkg install nano bash acl coreutils-chroot binutils perl tar wget`  
  
4. Before upgrading DD-WRT, it is best to remove the Entware drive, or at least disable USB support. Upgrading DD-WRT should not cause any problem to your Entware installation, so long as the devs do not change the PATH or LD_LIBRARY_PATH variables mentioned above. After upgrading, just plug the drive back in or enable USB support again. Then open a SSH terminal and issue the following commands:  
4.1. # `opkg update` (click enter)  
4.2. # `opkg upgrade` (click enter)  
  
[Next --> Debian](https://github.com/observative/D-Link_DIR-868L-A1/wiki/Debian)  