I've updated the steps from [Setting up a GIT Server](https://devjlanza.wordpress.com/2012/08/09/setting-up-a-git-repository-on-dd-wrt-with-usb-storage/) to use DD-WRT-3.0 as it runs kernal 4.4 and my router has an armv7 processor.

1. Set up an external [USB](https://github.com/observative/D-Link_DIR-868L-A1/wiki/NAS-Server-w-external-USB).  
2. Install [Entware](https://github.com/observative/D-Link_DIR-868L-A1/wiki/Entware).  
3. Open SSH and login to the router, then enter the following into the terminal:  
3.1. # `opkg install git git-http nano` (press enter)  
4. **Configure GIT Server environment:**  Once we have installed all the required programs, it is time to configure the system to be run as a server. First of all we are creating a new user in DD-WRT. The procedure consists on manually modify /etc/passwd and /etc/group files to include the new user and group configuration. However, any change you make on these files is lost on next reboot unless you have [JFFS2 enabled](https://www.dd-wrt.com/wiki/index.php/Jffs). The solution is to generate a [startup script](https://www.dd-wrt.com/wiki/index.php/Startup_Scripts) that creates the user and group on every boot...until another method is found.    
4.1. First thing to do is to create the startup script. Placed it in /opt/usr/bin and it will execute all the *.startup files under /opt/etc/config. Enter the following commands in the ssh terminal:  
4.1.1. # `mkdir -p /opt/usr/bin`  
4.1.2. # `cd /opt/usr/bin`  
4.1.3. # `cat > startup-scripts`  
4.1.4. Enter the following 4 lines pressing enter after each line:  
`#!/bin/sh`  
`for I in '/bin/ls /opt/etc/config/*.startup';do`  
`sh $I &`  
`done`  
4.1.5. Press Ctrl+D to save and return to the prompt.  
4.1.6. # `chmod +x startup-scripts`  
4.2. It is important to set the system to use this new script on each boot.  
4.2.1. From the router Web GUI, go to Administration-->Commands.  
4.2.2. Enter the following into the Commands text area:  
`/opt/usr/bin/startup-scripts`  
4.2.3. Click "Save Startup".  
4.3. Now it is time to create the scripts to run on startup.From the SSH terminal enter the following:  
4.3.1. # `mkdir -p /opt/etc/config`  
4.3.2. # `cd /opt/etc/config`  
4.3.3. # `cat > useradd.startup`  
4.3.4. Enter the following 3 lines pressing enter after each line (remove wordwrap from last line):  
`#!/bin/sh`  
`echo 'git:x:120:' >> /tmp/etc/group`  
`echo 'git:x:120:120:git version control,,,:/opt/home/git:/opt/bin/git-shell' >> /tmp/etc/passwd`  
4.3.5. Press Ctrl+D to save and return to the prompt.  
4.3.6. # `chmod +x useradd.startup`  