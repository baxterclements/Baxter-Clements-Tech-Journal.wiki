## Baseline Centos   
* Grab centos iso from foster synology
* make new centos VM with 2 gb ram, 2 hdd 16gb and 30gb both thin provision, make boot from datastore
* install centos and update it
* pick infrastructure server and install it on the 16gb hdd
* create deployer admin user
* **yum -y install update**
* **yum clean all**
* **sys-unconfig**
* after it turns off change boot to client device
* take snapshot called base
* put on 480-wan  

## Powershell PowerCLI and vCenter Connection  
* in xubuntu WAN
* **sudo snap install powershell --classic**
* **sudo snap install code --classic
* **code --install-extension ms-vcode.Powershell**
* **pwsh**
* In powershell
* **install-module vmware.powercli -scope currentuser** answer **A**
* 