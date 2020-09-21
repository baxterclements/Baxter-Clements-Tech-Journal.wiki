## [Video](https://drive.google.com/file/d/1s9IXeo33EjYNQOgad7_bIyK5jyhS6J6A/view?usp=sharing)
### vyos configs
* Nat source rule to allow  otp out  
![](https://i.imgur.com/1q74kOz.jpg)
* Nat destination rule to send http requests to the proxy servers  
![](https://i.imgur.com/CHGSlDz.jpg)

### haproxy and virtual IP configs  
* Download haproxy and keepalived on both ha boxes  
* create  keepalived config /etc/keepalived/keepalived.conf  
![](https://i.imgur.com/Dow5NCW.jpg)  
* add following to /etc/haproxy/haproxy.cfg  
![](https://i.imgur.com/p0U0KyF.jpg)  
* make sure that one of your haproxy servers has their priority set to 100