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
* **sudo snap install code --classic**
* **code --install-extension ms-vcode.Powershell**
* **pwsh**
* In powershell
* **install-module vmware.powercli -scope currentuser** answer **A**
* **set-powercliconfiguration -invalidcertificateaction ignore** answer **A**
* **set-powercliconfiguration -participateinceip $false -scope user** answer **A**
* **connect-viserver -server vcenter.baxter.local** enter admin user and password  

## Creating BASE-VMS
* In vsphere create folder BASE-VMS
* In PowerShell on Xubuntu-wan
* **$basevm = Get-VM -Name "Centos7**
* **$snapshot = get-snapshot -vm $basevm -name "Base"**
* **$vmhost = get-host -name super3.cyber.local**
* **dstore = get-datastore -name datastore2-super3**
* **$folder = get-folder -name "BASE-VMS**
* **$newvm = New-VM -nsme "Centos.7.base.f20.linked" -vm $basevm -linkedclone -referencesnapshot $snapshot -vmhost $vmhost -datastore $dstore -location $folder**
* In VMware,  right click Centos.7.base.f20.linked, click clone to virtual machine, name it centos.7.base.f20, put it in BASE-VMS, use datastore2, finish
* take snapshot of centos.7.base.f20 called base
* do the same for each VM

## Installing FOG
* Configure centos with hostname fog and make a named admin user and give it the ip 10.0.17.5 and set dns and gateway
* **fdisk /dev/sdb** use following inputs **n, p, enter, enter, enter, w**  
* **mkfs.ext4 /dev/sdb1**
* **vim /etc/fstab**  
![](https://i.imgur.com/sGLr3ud.jpg)
* **mkdir /images**
* **chown -R root:fogproject /imgages**
* **mount -a**
* **mount**  
* ** cd ~ **
* **for service in http https tftp ftp mysql nfs mountd rpc-bind proxy-dhcp; do firewall-cmd --permanent --zone=public --add-service=$service; done**
* **yum install git**
* **mkdir /home/baxter/foginstall**
* **cd /home/baxter/foginstall/**
* **git clone https://github.com/fogproject/fogproject.git**
* **cd fogproject/bin**
* **sudo ./installfog.sh** use following inputs
* **1, N, N, n, n, n, n, y, n, y**
* go to url and hit install now
* **enter**
* go to fog and change user password

## fog Capture and Deploy  
* add option 66-10.0.17.5 and 67-undionly.kpxe to dhcp 
* create a linked clone of Xubuntu
* go into settings and change boot options to bios
* go to fog dashboard and click images
* create new image xubuntu.20.04-f20, change image type to multiple partition image, change os to linux
* boot linked clone
* change boot to network boot
* hit quick registration and inventory
* once it starts to boot turn off vm
* vchange boot to boot to bios
* in fog go to hosts
* connect the image to host
* go to tasks and list hosts and click the orage button
* boot linked clone
* boot from network save and exit
* after capture shutdown
* make new vm, xubuntu-fog-deploy, datastore2, esxi 6.5, linux ubuntu 64, 480-wan, finish
* make it boot to bios
* boot form network
* hit deploy image
* pick image
