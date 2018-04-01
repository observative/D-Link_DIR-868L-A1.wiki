The only option currently available for git server other than just a git server is Gogs. That is to say if you want a git server with a GUI and you're running and armv5 or armv7 then [Gogs](https://gogs.io/) is the answer.
  
[Git - Setting Up the Server](https://git-scm.com/book/en/v2/Git-on-the-Server-Setting-Up-the-Server)  
  
I've updated the steps from [Setting up a GIT Server](https://devjlanza.wordpress.com/2012/08/09/setting-up-a-git-repository-on-dd-wrt-with-usb-storage/) to use DD-WRT-3.0 as it runs kernal 4.4 and my router has an armv7 processor.

1. Set up an external [USB](https://github.com/observative/D-Link_DIR-868L-A1/wiki/External-USB).  
2. Install [Entware](https://github.com/observative/D-Link_DIR-868L-A1/wiki/Entware). 
5.7. # `ln -s /mnt/sda3/repositories /opt/home/git/repositories`  
Directory repositories is the place where the different project will be stored. Symlink the repositories directory on the data partition to the opt partition's home/git folder to provide additional storage.  
5.8. # `chown -R git:git git`  
Remember that, as whenever doing something under git user home directory, we should set the correct ownership.  
  
10. And we are done!!! Well not quite. There is the subject of web management of git. There are the following choices that seem viable for use on a router with limited horsepower:  
10.1. [Git - git-http-backend Lighttpd Documentation](https://git-scm.com/docs/git-http-backend#git-http-backend-Lighttpd) since DD-WRT comes with Lighttpd.  
10.2. [GitLab Community Edition](https://gitlab.com/gitlab-org/gitlab-ce)  
Before trying to install gitlab, you need to install [Debian](https://github.com/observative/D-Link_DIR-868L-A1/wiki/Debian-Jessie).  
10.2.1. [How to Install Gitlab on Debian 8 (Jessie)](https://www.howtoforge.com/tutorial/how-to-install-gitlab-on-debian-8/)  
10.2.2. [Setup GitLab on Debian 7 with existing Apache Web Server](https://kevingoedecke.me/2015/09/17/setup-gitlab-on-debian-7-with-existing-apache-webserver/)  
  
[Next --> Plex Server](https://github.com/observative/D-Link_DIR-868L-A1/wiki/Plex-Server)  