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
  
5. References  
5.1. [svn.dd-wrt.com](http://svn.dd-wrt.com/)  
5.2. [Home · Entware/Entware Wiki](https://github.com/Entware/entware/wiki)  
5.3. [Home · RMerl/asuswrt-merlin Wiki](https://github.com/RMerl/asuswrt-merlin/wiki)  
