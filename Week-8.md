# Privacy Technology Research and Prototype   
#SoftEther 
![](https://i.imgur.com/yCSxpc5.jpg)  

## Build Procedures  
### AWS  
Create a Ubuntu Server 20.04 LTS, Make sure to auto assign an IP  
* Make a new security group  
  * allow ports 14147, 1194 as well as RDP, ICMP, SSH
Launch with your key pair and ssh in  
on the ubuntu server run the following commands to download SoftEther  
* wget https://www.softether-download.com/files/softether/v4.34-9745-rtm-2020.04.05-tree/Linux/SoftEther_VPN_Client/64bit_-_Intel_x64_or_AMD64/softether-vpnclient-v4.34-9745-rtm-2020.04.05-linux-x64-64bit.tar.gz  
* tar xzvf softether-vpnclient-v4.34-9745-rtm-2020.04.05-linux-x64-64bit.tar.gz  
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