## Setup LDAPS

First, you need to open ports 389 and 636 on your windows server  
![](https://i.imgur.com/veWKPcX.jpg)  
Next, you need to add certificate services to your ad01 server.  
Next, you need to create a cert and sign it.  
After that, you will need to transfer that cert to your Linux server.   
You will need to put that cert in /usr/local/share/ca-certificate  
Then run:  
* sudo update-ca-certificates  

Next, connect with ldap with ssl.  