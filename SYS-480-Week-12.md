## Ubuntu on SuperX  
Mount the ubuntu iso from the foster-synology share.  
Reboot the server and hit f11 to open the boot menu.  
Select the CDROM and hit enter then select ubuntu.  
Go through the installation and make sure to install ssh server  

## Networking  
Make sure your /etc/netplan/your_file.yaml look like this  
![](https://i.imgur.com/oOIdctA.jpg)  

## Install docker  
run these commands to install docker  
* sudo apt-get update
* sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common  
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -  
* sudo apt-key fingerprint 0EBFCD88  
```
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   focal \
   stable"
```  
* sudo apt-get install docker-ce docker-ce-cli containerd.io  
Verify docker is installed 
* sudo docker run hello-world  

## sshfs  
On the super ubuntu server clone your git repo  
make a directory called docker  

on the xubuntu system 
* sudo apt-get install sshfs 
* mkdir super3-mount
* sshfs baxter@192.168.3.28:Baxter-Clements-Tech-Journal/480/docker super3-mount
