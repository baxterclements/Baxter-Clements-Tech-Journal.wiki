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

## Installing Wordpress  
on apache server  
* mysql -u root -p  
in mysql  
* CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;  
* GRANT ALL ON wordpress.* TO 'wordpressuser'@'localhost' IDENTIFIED BY 'password';
* FLUSH PRIVILEGES;  
* EXIT;  
On the apache server  
* sudo apt install php-curl php-gd php-mbstring php-xml php-xmlrpc php-soap php-intl php-zip -y
* sudo systemctl restart apache2
* sudo vim /etc/apache2/sites-available/wordpress.conf
add following to wordpress.conf  
```
<Directory /var/www/wordpress/>
    AllowOverride All
</Directory>
```  
* sudo a2enmod rewrite
* sudo apache2ctl configtest
* sudo systemctl restart apache2  
* cd /tmp
* curl -O https://wordpress.org/latest.tar.gz
* tar xzvf latest.tar.gz
* touch /tmp/wordpress/.htaccess  
* cp /tmp/wordpress/wp-config-sample.php /tmp/wordpress/wp-config.php
* mkdir /tmp/wordpress/wp-content/upgrade  
* sudo cp -a /tmp/wordpress/. /var/www/wordpress
* sudo chown -R www-data:www-data /var/www/wordpress
* sudo find /var/www/wordpress/ -type d -exec chmod 750 {} \;
* sudo find /var/www/wordpress/ -type f -exec chmod 640 {} \;  
* curl -s https://api.wordpress.org/secret-key/1.1/salt/  
copy and paste into **/var/www/wordpress/wp-config.php**  
set the following   
![](https://i.imgur.com/eRgvbtV.jpg)  
conplete the installation through the web console

## Discord SSO  
Go to the WordPress Dashboard -> Plugins and click on Add New  
Search for a WordPress OAuth Single Sign-On plugin and click on Install Now and then activate  
log into https://discordapp.com/login?redirect_to=%2Fdevelopers%2Fapplications%2Fme and click new application  
Provide a name and click create  
go to OAuth2 and add your URL as the redirect  
Go to the Configure OAuth tab and configure App Name, Client ID, Client Secret that can be found in the discord developer portal  
![](https://i.imgur.com/LtRvfEc.jpg)  
click test configuration and go to Attribute / Role Mapping  
select username from the dropdown menu  
[ ](https://plugins.miniorange.com/guide-to-configure-discord-as-oauth-server)
