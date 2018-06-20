These steps are written for Linux. Software used is available for other platforms, with quite possibly different names.  
  
1. Prerequisites for flashing D-Link DIR-868L  
1.2. Download D-Link current OEM Firmware [DIR868LA1-REVA-FIRMWARE-X.XXX.zip](http://support.dlink.com/ProductInfo.aspx?m=DIR-868L)  
1.3. Download DD-WRT revA [factory-to-ddwrt.bin](https://download1.dd-wrt.com/dd-wrtv2/downloads/betas/2018/03-26-2018-r35531/dlink-dir868l-reva/factory-to-ddwrt.bin)  
1.4. Download DD-WRT revA [dir868a-webflash.bin](https://download1.dd-wrt.com/dd-wrtv2/downloads/betas/2018/03-26-2018-r35531/dlink-dir868l-reva/dir868a-webflash.bin)  
1.6. Install Tftp: [How To Install, Configure and Run Linux Tftp Client](https://www.poftut.com/install-configure-run-linux-tftp-client/)  
1.7. Install PuTTY: `sudo apt-get install putty`  
1.8. [Terminal software and USB Port Permissions](https://wiki.openwrt.org/doc/hardware/port.serial)  
1.9. [USB to Serial - Port and Permissions](https://forums.linuxmint.com/viewtopic.php?t=135914)  
  
2. [Router Preparation](https://www.dd-wrt.com/phpBB2/viewtopic.php?p=974411#974411)  
2.1. To open the router, you'll need to remove the rubber feet on the bottom to expose 3 screws.  
2.2. Then, you'll need to remove the circular sticker up top, nice and slow it's glued on with a moderate adhesive.  
2.3. Underneath are another 3 screws to be removed.  
2.4. Then you can separate the case by sliding the two halves in opposite directions.  
2.5. Locate the serial connection between the two LEDs: * ***  
2.6. Connect the blue wire to the first one, the black to the 3rd (in between the cluster of 3), and the yellow to the rightmost one. Unless you have a high wattage iron, you may have difficulty with the ground (black) one.  Feel free to use any ground if necessary. The red wire does not need to be attached.  
  
3. Serial Adapter  
You will need a serial adapter from your computer to the router in order to flash the router. Two options follow.  
3.1. Option 1: [Arduino Uno (REV3) as USB to serial cable](https://wiki.openwrt.org/doc/hardware/port.serial.cables)  
![Arduino-LevelShift-DIR868 Fritzing diagram](https://github.com/observative/D-Link_DIR-868L-A1/blob/master/Arduino/Fritzing/DIR-868L-A1_fritz.png?raw=true)  
3.1.1. Since your router is very likely to have its I/O pins working at 3.3V (TTL level voltage), you'll need a level shifter to change the level from 3.3V to your arduino/computer level (the resistor jumper board between the arduino and router).  
3.1.2. Place a jumper from ground to reset on the Arduino to passthrough the serial connection.  
3.2. Option 2: [USB TTL cable](https://forum.dd-wrt.com/phpBB2/viewtopic.php?p=974411#974411)  
3.3. Once the correct pins are identified, connect your level shifter(adapter wires) with the router pins, and the other side of the serial adapter to the usb port on the PC.  
  
4. Flashing the Router  
4.1. [Recover From A Bad Flash](https://wiki.dd-wrt.com/wiki/index.php/Recover_from_a_Bad_Flash#Recovering_with_TFTP)  
4.2. [Serial Recovery](https://wiki.dd-wrt.com/wiki/index.php/Serial_Recovery)  
4.3. [TFTP Flash](https://wiki.dd-wrt.com/wiki/index.php/TFTP_flash#Linux_2)  
4.4. [Flashing DLink DIR-868L with optimum firmware](https://www.dd-wrt.com/phpBB2/viewtopic.php?p=974411#974411)  
Use 115200/8/N/1, and keep trying ctrl+c on powerup. You should land at CFE> if successful.  
Now, issue: `flash -noheader : flash1.trx`  
Timing is critical and you may need to try a few times to get it. Set your ip static to 192.168.1.2/255.255.255.0 and tftp your firmware of choice.  
Code: to enable 5G  
`nvram unset devpath1`  
`nvram commit`  
`reboot`  
![](https://github.com/observative/D-Link_DIR-868L-A1/raw/master/images/Screenshot%20from%202018-02-17%2016-44-17.png)  
  
5. References and other unorganized notes  
5.1. If the 5GHz can't be seen once activated, change the channel and apply settings.  
5.2. [How to Enable a Guest Access Point](https://www.howtogeek.com/153827/how-to-enable-a-guest-access-point-on-your-wireless-network/)  
5.3. [DD-WRT Wiki](https://www.dd-wrt.com/wiki/index.php/D-Link_DIR-868L)  
5.4. [CFE [OpenWrt Wiki]](https://wiki.openwrt.org/doc/techref/bootloader/cfe)  
5.5. [Compiling DD-WRT](https://www.dd-wrt.com/phpBB2/viewtopic.php?p=1106806&highlight=debian#1106806)  
  
[Next --> USB](https://github.com/observative/D-Link_DIR-868L-A1/wiki/USB)  