## Self Signed Cert
On your apache server run these commands  
* sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/apache-selfsigned.key -out /etc/ssl/certs/apache-selfsigned.crt  
Enter the relavent information  
* sudo vim /etc/apache2/conf-available/ssl-params.conf  
add the following to ssl-params.conf  
```
SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
SSLProtocol All -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
SSLHonorCipherOrder On
# Disable preloading HSTS for now.  You can use the commented out header line that includes
# the "preload" directive if you understand the implications.
# Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
Header always set X-Frame-Options DENY
Header always set X-Content-Type-Options nosniff
# Requires Apache >= 2.4
SSLCompression off
SSLUseStapling on
SSLStaplingCache "shmcb:logs/stapling-cache(150000)"
# Requires Apache >= 2.4.11
SSLSessionTickets Off
```  
* sudo cp /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-available/default-ssl.conf.bak  
* sudo vim /etc/apache2/sites-available/default-ssl.conf
Add the marked sections  
![](https://i.imgur.com/h23xhXm.jpg)  
* sudo ufw allow 'Apache Full'
* sudo a2enmod ssl
* sudo a2enmod headers
* sudo a2ensite default-ssl
* sudo a2enconf ssl-params 
* sudo apache2ctl configtest 
* sudo systemctl restart apache2

## 
