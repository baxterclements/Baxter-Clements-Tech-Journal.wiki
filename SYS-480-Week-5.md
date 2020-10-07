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