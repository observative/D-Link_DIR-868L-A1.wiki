I've updated the steps from [Setting up a GIT Server](https://devjlanza.wordpress.com/2012/08/09/setting-up-a-git-repository-on-dd-wrt-with-usb-storage/) to use DD-WRT-3.0 as it runs kernal 4.4 and my router has an armv7 processor.

1. Set up an external [USB](https://github.com/observative/D-Link_DIR-868L-A1/wiki/External-USB).  
2. Install [Entware](https://github.com/observative/D-Link_DIR-868L-A1/wiki/Entware).  
3. Install git and git-http by opening an SSH terminal, logging into the router then entering the following into the terminal and pressing enter:  
3.2. # `opkg install git git-http`  
4. Configure GIT Server: Create a git user in DD-WRT by entering the following into the terminal and pressing enter after each line:  
4.1. # `echo 'git:x:120:' >> /etc/group`  
4.2. # `echo 'git:x:120:120:git version control,,,:/opt/home/git:/opt/bin/git-shell' >> /etc/passwd`  
4.3. Restart the router from the Web-->Administration-->Management  "Reboot router".
5. Configure GIT Server: Create the home directory for the git user by entering the following into the ssh terminal and pressing enter after each line:  
5.1. # `mkdir -p /opt/home/git`  
5.2. # `cd /opt/home/git`  
5.3. # `mkdir .ssh`  
Directory .ssh will hold the file authorized_keys of the users you want to grant access to the git repository.  
5.4. # `touch .ssh/authorized_keys`  
5.5. # `mkdir git-shell-commands`  
By using git-shell command as the shell, git is not able to access a complete shell but only the commands we set under the directory git-shell-commands. For the moment git-shell-commands is left blank, but you can copy the examples files from your desktop git installation located at /usr/share/doc/git/contrib/git-shell-commands/, where you also have more information about git-shell.  
5.6. # `cd ..`  
5.7. # `ln -s /mnt/sda3/repositories /opt/home/git/repositories`  
Directory repositories is the place where the different project will be stored. Symlink the repositories directory on the data partition to the opt partition's home/git folder to provide additional storage.  
5.8. # `chown -R git:git git`  
Remember that, as whenever doing something under git user home directory, we should set the correct ownership.  
6. Configure GIT Server:  Add a new user by add a public key to the authorized_keys file on the server. On your laptop open a terminal and execute the following to generate the private and public key:  
6.1. $ `cd ~`  
6.2. $ `ssh-keygen -t rsa`  
6.3. $ `cd .ssh`  
6.4. $ `ls -l`  
6.5. $ `cat id_rsa.pub`  
6.6. $ `scp ~/.ssh/id_rsa.pub root@router.addr:/opt/home/git/.ssh`  
6.7. From the SSH terminal to the router, enter the following pressing enter after each line:  
6.8. # `cd /opt/home/git/.ssh`  
6.9. # `cat id_rsa.pub >> authorized_keys`  
6.10. # `rm -rf id_rsa.pub`  
And a new user has access granted to the server. For each new user follow the same steps.  
7.  Configure GIT Server:  Create a new repository by entering the following into the router ssh terminal:  
7.1. # `cd /data/repositories`  
7.2. # `mkdir project.git`  
7.3. # `cd project.git`  
7.4. # `git --bare init`  
7.5 # `cd ..`  
7.6. # `chown -R git:git project.git`  
8. GIT Server Usage: Now on your laptop you can push the first version of their project into that repository by adding it as a remote and pushing up a branch.  
8.1. $ `cd myproject`  
8.2. $ `git init`  
8.3. $ `git add .`  
8.4. $ `touch README`  
8.5. $ `git add README`  
8.6. $ `git commit -m 'initial commit'`  
8.7. $ `git remote add origin git@router.addr:repositories/project.git`  
8.8. $ `git push origin master`  
9. At this point, the others can clone it down and push changes back up just as easily:  
9.1. $ `git clone git@gitserver:/opt/git/project.git`  
9.2. $ `vim README`  
9.3. $ `git commit -am 'fix for the README file'`  
9.4. $ `git push origin master`  
10. And we are done!!! Well not quite. There is the subject of web management of git. There are the following choices that seem viable for use on a router with limited horsepower:  
10.1. [Git - git-http-backend Lighttpd Documentation](https://git-scm.com/docs/git-http-backend#git-http-backend-Lighttpd) since DD-WRT comes with Lighttpd.  
10.2. [GitLab Community Edition](https://gitlab.com/gitlab-org/gitlab-ce)  
Before trying to install gitlab, you need to install [Debian](https://github.com/observative/D-Link_DIR-868L-A1/wiki/Debian-Jessie).  
10.2.1. [How to Install Gitlab on Debian 8 (Jessie)](https://www.howtoforge.com/tutorial/how-to-install-gitlab-on-debian-8/)  
10.2.2. [Setup GitLab on Debian 7 with existing Apache Web Server](https://kevingoedecke.me/2015/09/17/setup-gitlab-on-debian-7-with-existing-apache-webserver/)  
  
[Next --> Plex Server](https://github.com/observative/D-Link_DIR-868L-A1/wiki/Plex-Server)  