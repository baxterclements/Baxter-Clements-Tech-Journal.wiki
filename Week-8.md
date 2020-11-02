# Privacy Technology Research and Prototype   
# SoftEther 
![](https://i.imgur.com/yCSxpc5.jpg)  

## Build Procedures  
### AWS  
Create a Ubuntu Server 20.04 LTS, Make sure to auto assign an IP  
* Make a new security group  
  * allow ports 14147, 1194 as well as RDP, ICMP, SSH
Launch with your key pair and ssh in  
on the ubuntu server run the following commands to download SoftEther  
* wget https://www.softether-download.com/files/softether/v4.34-9745-rtm-2020.04.05-tree/Linux/SoftEther_VPN_Server/64bit_-_Intel_x64_or_AMD64/softether-vpnserver-v4.34-9745-rtm-2020.04.05-linux-x64-64bit.tar.gz  
* tar xzvf softether-vpnserver-v4.34-9745-rtm-2020.04.05-linux-x64-64bit.tar.g  
* apt-get install build-essential -y  

First “cd” into the vpnserver directory and run make to compile SoftEther into an executable file  
* cd vpnserver
* make  
Now that SoftEther is compiled we can move the vpnserver directory to someplace else, here we move it to usr/local  
* cd ..  
* mv vpnserver /usr/local  
* cd /usr/local/vpnserver/  
And then change the files permission in order to protect them  
* chmod 600 *
* chmod 700 vpnserver
* chmod 700 vpncmd  

If you like SoftEther to start as a service on startup create a file named vpnserver in /etc/init.d directory and change it to the following:  
First, create and open the file
* vi /etc/init.d/vpnserver  
And paste the following into the file:
```
#!/bin/sh
# chkconfig: 2345 99 01
# description: SoftEther VPN Server
DAEMON=/usr/local/vpnserver/vpnserver
LOCK=/var/lock/subsys/vpnserver
test -x $DAEMON || exit 0
case "$1" in
start)
$DAEMON start
touch $LOCK
;;
stop)
$DAEMON stop
rm $LOCK
;;
restart)
$DAEMON stop
sleep 3
$DAEMON start
;;
*)
echo "Usage: $0 {start|stop|restart}"
exit 1
esac
exit 0
```  
Now change the permission for the startup script and start vpnserver using command below
* chmod 755 /etc/init.d/vpnserver && /etc/init.d/vpnserver start  
Use the command below make it to run at startup:
* update-rc.d vpnserver defaults  
We have to check if the VPN server is working
* cd /usr/local/vpnserver
* ./vpncmd
Now press 3 to choose Use of VPN Tools and then type  
* Check
* Exit  
We need to change the admin Password  
* ./vpncmd 
* 1 
* ServerPasswordSet  
To use SoftEther we must first create a Virtual Hub.  
Create a hub named VPN    
* HubCreate VPN
* Hub VPN

Now we need to enable secure NAT. Enable SecureNAT using the command below  
* SecureNatEnable  
Now create a User  
* UserCreate baxter
* UserPasswordSet baxter  
To enable L2TP/IPsec VPN server you can use the command below  
* IPsecEnable  
Choose **yes, yes, no** Then enter a key  
SoftEther can clone the functions of Microsoft SSTP VPN Server and OpenVPN Server. But before we enable these we have to generate a self-signed SSL certificate for our server.  
* ServerCertRegenerate [CN]
* ServerCertGet ~/cert.cer
**Exit** and change the permissions on the cert file to allow for the clients to download it. 
* cd ~
* chmod o+rw cert.cer
We will download this later.  
* cd /usr/local/vpnserver
* ./vpncmd
* 1  
Now that we have created and registered a SSL Certificate for our server, we can enable SSTP function with this command  
* SstpEnable yes
* OpenVpnEnable yes /PORTS:1194  
Here we create a sample configuration file and save it to config.zip  
* OpenVpnMakeConfig ~/config.zip
## Clients  
On your personal computer use any SFTP client to downlaod **cert.cer** and **config.zip**  

Make a AWS windows server with the same security group as the last one  
On both the window server and on your personal computer do the following  
Right Click START then RUN  and type mms and hit enter  
On the File menu, click Add/Remove Snap-in.  
In the Add/Remove Snap-in dialog box, click Add.  
In the list of Available Standalone Snap-ins, select Certificates.  
Click Add.  
Select Computer account, and then click Next.  
In the Select Computer dialog box, ensure that Local computer (the computer this console is running on) is selected, and then click Finish.  
Click Close, and then click OK.  
In the left pane of the Certificates console, expand Certificates (Local Computer).  
Expand Trusted Root Certification Authorities.  
Right-click Certificates, point to All Tasks, and then click Import.  
In the Import Wizard, click Next.  
Click Browse, go to the location where you saved the certificate and then click Open.  
Click Next.  
Accept the default value Place all certificates in the following store. Under Certificate store, ensure that Trusted Root Certification Authorities appears.  
Click Next.   
Click Finish.    
Download the Softether client from here  
https://www.softether-download.com/files/softether/v4.34-9745-rtm-2020.04.05-tree/Windows/SoftEther_VPN_Client/softether-vpnclient-v4.34-9745-rtm-2020.04.05-windows-x86_x64-intel.exe  
Run it to install  
Open the client manager  
Make a new virtual adapter called VPN  
![](https://i.imgur.com/uGz47nl.jpg)  
Then make a new VPN Connection setting  
![](https://i.imgur.com/bVHgsOO.jpg)  
![](https://i.imgur.com/WtKyoIx.jpg)  
Make sure to click Specify Indivdual Cert and select the Cert  
Right click the connection and select connect.  

## Testing
Open the RDP client on your personal computer and enter 192.168.30.10  
Enter the username and password from AWS  
