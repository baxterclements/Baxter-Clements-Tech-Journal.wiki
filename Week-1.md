## vyos setup
* Setup interfaces  
![Interfaces](https://i.imgur.com/VYDxiT8.jpg)  
* Setup VRRP  
![](https://i.imgur.com/iKZEm9B.jpg)  
* Setup NAT  
![](https://i.imgur.com/8Igm7sA.jpg)  
![](https://i.imgur.com/Rc1bYJH.jpg)  
* Set Default Gateway  
![](https://i.imgur.com/f06odtv.jpg)  
* set hostname and name servers
  * set system host-name foo
  * set system name-server x.x.x.x

## Web01
* Setup networking  

  * systemctl restart network

* create web server
  * yum install httpd -y  
* set up index page
  * vim /var/www/html/index.html
  * systemctl start httpd
  * systemctl enable httpd
* set up firewall rules
  * firewall -cmd --add-port=80/tcp --permanent
  * firewall -cmd --add-port=22/tcp --permanent
* set up google authenticator
  * yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
  * yum install google-authenticator
* start google authenticator
  * google-authenticator
  * scan qr code with google authenticator phone app
  * answer questions
  * vi /etc/pam.d/sshd **add line "** auth required pam_google_authenticator.so **"**
  * vi /etc/ssh/sshd_config **change** "ChallengeResponseAuthentication" from "no" to "yes"
  * system ctl restart sshd
  