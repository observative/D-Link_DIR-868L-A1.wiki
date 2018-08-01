These steps are written for Linux. Software used is available for other platforms, with quite possibly different names.  
  
1. Prerequisites for flashing D-Link DIR-868L  
1.2. Download and extract the D-Link current OEM Firmware [DIR868LA1-REVA-FIRMWARE-X.XXX.zip](http://support.dlink.com/ProductInfo.aspx?m=DIR-868L)  
1.3. Download DD-WRT revA [factory-to-ddwrt.bin](https://download1.dd-wrt.com/dd-wrtv2/downloads/betas/2018/03-26-2018-r35531/dlink-dir868l-reva/factory-to-ddwrt.bin)  
1.4. Download DD-WRT revA [dir868a-webflash.bin](https://download1.dd-wrt.com/dd-wrtv2/downloads/betas/2018/03-26-2018-r35531/dlink-dir868l-reva/dir868a-webflash.bin)  
1.5. [Install Tftp](https://www.poftut.com/install-configure-run-linux-tftp-client/): `sudo apt-get install tftp`  
1.6. [Install PuTTY](https://www.linuxhelp.com/how-to-install-putty-0-67-on-linux-mint-18-3/): `sudo apt-get install putty`  
  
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
3.3. Once the correct pins are identified, connect your level shifter(adapter wires) with the router pins, and the other side of the ttl serial adapter/arduino to the usb port on the PC.  
  
4. Flashing the Router  
[Terminal software and USB Port Permissions](https://wiki.openwrt.org/doc/hardware/port.serial)  
[USB to Serial - Port and Permissions](https://forums.linuxmint.com/viewtopic.php?t=135914)  
[Recover From A Bad Flash](https://wiki.dd-wrt.com/wiki/index.php/Recover_from_a_Bad_Flash#Recovering_with_TFTP)  
[Serial Recovery](https://wiki.dd-wrt.com/wiki/index.php/Serial_Recovery)  
[TFTP Flash](https://wiki.dd-wrt.com/wiki/index.php/TFTP_flash#Linux_2)  
[Flashing DLink DIR-868L with optimum firmware](https://www.dd-wrt.com/phpBB2/viewtopic.php?p=974411#974411)  
4.1. First you need to determine the USB port your adapter is connected to on your PC.  
Open a terminal with the adapter unplugged, and enter the following command: `lsusb`  
Now plug in the adapter and run the command again. The adapter should now be listed. Make note of the "Bus" number and the "Device" number, you will need it for PuTTY settings.  
![Linux lsusb command](https://github.com/observative/D-Link_DIR-868L-A1/blob/master/images/20180620_DD-WRT_lsusb-command.png?raw=true)  
4.2. Open PuTTY and enter the following settings for a new session, use 115200/8/N/1 and change the "serial line" to the "Bus number" you obtained in step 4.1:  
![Linux lsusb command](https://github.com/observative/D-Link_DIR-868L-A1/blob/master/images/20180620_DD-WRT_PuTTY-session-settings.png?raw=true)  
`Baud: 115200`  
`Data bits: 8`  
`Stop Bits: 1`  
`Parity: none`  
`Flow control: None`  
4.3. Save the PuTTY session as you might need to do this more than once:  
![Linux lsusb command](https://github.com/observative/D-Link_DIR-868L-A1/blob/master/images/20180620_DD-WRT_PuTTY-session-save.png?raw=true)  
Leave PuTTY open and continue to the next step.  
4.4. Next the Ethernet connection needs to be made. Plug an Ethernet cable from the PC to port 1 on the router, and set the PC's ethernet address to the following:  
`Static IP: 192.168.0.2`  
`Submask: 255.255.255.0`  
`Gateway: 192.168.0.1`  
4.5. Open a terminal and change directory to where you downloaded the D-Link OEM firmware to.  
4.6. Prepare the tftp utility to flash the STOCK firmware for your router so all you need to do is Ctrl+Shift+v to paste and then hit enter to execute. Copy the following lines to the PC clipboard (highlight and press Ctrl+c):  
    `tftp 192.168.0.1`  
    `binary`  
    `rexmt 1`  
    `timeout 60`  
    `put DIR868LA1_FW112b04.bin`  
    NOTE: change the filename to the current version.  
4.7. From PuTTY, start the session to the router by clicking "Open".  
4.8. You have less than a second at power-up to break CFE and stop the boot to allow serial command entry in a terminal. Do this by pressing and holding ctrl+c while simultaneously powering on the router. You should land at `CFE>` if successful, if not try try again. The time window to do this is less than a second or two. Ensure the Scroll Lock key is off and Flow Control is off or none, or the boot will not stop.  
4.8.1. Watching the PuTTY terminal window, boot the router and immediately start pressing Ctrl-c until you see the cfe prompt.  
4.9. Execute the `nvram erase` command at the `CFE>` prompt.  
4.10. You are going to tell the router to accept a tftp flash of firmware from PuTTY. It times out quickly so that is why you needed to get the tftp terminal ready to launch. After issuing the PuTTY command the router will want an upload of the firmware from tftp, it will time out after three tries. If it times out again you need to re-issue the commands again. Tftp will upload the firmware, program the router, and then you will be back at the cfe prompt. This will take some time. You will see what is happening in the console.  
4.10.1. Issue the following command into the PuTTY session and press enter: `flash -noheader : flash1.trx`  
4.10.2. Quickly switch to the tftp terminal, press Ctrl+Shift+v and press enter to upload the firmware.  
4.11. After the flash chip is programmed and you are back at the cfe prompt, issue a `go` command in PuTTY.  
The router will launch its new firmware. Let it boot: 2 ~ 3 times.  
![](https://github.com/observative/D-Link_DIR-868L-A1/raw/master/images/Screenshot%20from%202018-02-17%2016-44-17.png)  
4.12. Now install dd-wrt from the web interface at `http://192.168.1.1`.  
4.12.1. Flash the factory-to-ddwrt.bin  
4.12.2. Flash the webflash.bin second to complete the DD-WRT installation.
  
5. References and other unorganized notes  
5.1. If the 5GHz can't be seen once activated, change the channel and apply settings.  
5.2. [How to Enable a Guest Access Point](https://www.howtogeek.com/153827/how-to-enable-a-guest-access-point-on-your-wireless-network/)  
5.2.1. Code: to enable 5G  
`nvram unset devpath1`  
`nvram commit`  
`reboot`  
5.3. [DD-WRT Wiki](https://www.dd-wrt.com/wiki/index.php/D-Link_DIR-868L)  
5.4. [CFE [OpenWrt Wiki]](https://wiki.openwrt.org/doc/techref/bootloader/cfe)  
5.5. [Compiling DD-WRT](https://www.dd-wrt.com/phpBB2/viewtopic.php?p=1106806&highlight=debian#1106806)  
5.6 [How to install PuTTY 0.67 on Linux Mint 18.3](https://www.linuxhelp.com/how-to-install-putty-0-67-on-linux-mint-18-3/)  
5.7 [TFTP flash - DD-WRT Wiki](https://wiki.dd-wrt.com/wiki/index.php/TFTP_flash)  
  
[Next --> USB](https://github.com/observative/D-Link_DIR-868L-A1/wiki/USB)  