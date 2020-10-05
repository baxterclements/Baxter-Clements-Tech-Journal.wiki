# Redundant Mariadb   
**On all servers run**  
* yum install mariadb-server  
**Select u1 to be master, on that server run the following commands**  
* nano /etc/mysql/mariadb.conf.d/50-server.cnf  
![](https://i.imgur.com/JaVKtcj.jpg)  
![](https://i.imgur.com/8Qnfo15.jpg)  

**do the same thing on the other servers but change the server ID to 3 and 5 respectively.**  
 
*Systemctl restart mariadb  

**Enter a SQL shell on all servers with**  

* mysql -u root -p  
 
**On u1 enter**  

* CREATE USER 'slavename'@'LOCALHOST' IDENTIFIED BY 'password';
* GRANT REPLICATION SLAVE ON *.* TO 'slavename'@'localhost' IDENTIFIED BY 'password' WITH GRANT OPTION;
* CREATE USER 'slavename'@'10.0.5.11' IDENTIFIED BY 'password';
* GRANT REPLICATION SLAVE ON *.* TO 'slavename'@'10.0.5.11' IDENTIFIED BY 'password' WITH GRANT OPTION;
* CREATE USER 'slavename'@'10.0.5.12' IDENTIFIED BY 'password';
* GRANT REPLICATION SLAVE ON *.* TO 'slavename'@'10.0.5.12' IDENTIFIED BY 'password' WITH GRANT OPTION;
* FLUSH PRIVILEGES;  

**On u2 enter** 

* CREATE USER 'slavename'@'LOCALHOST' IDENTIFIED BY 'password';
* GRANT REPLICATION SLAVE ON *.* TO 'slavename'@'localhost' IDENTIFIED BY 'password' WITH GRANT OPTION;
* CREATE USER 'slavename'@'10.0.5.10' IDENTIFIED BY 'password';
* GRANT REPLICATION SLAVE ON *.* TO 'slavename'@'10.0.5.10' IDENTIFIED BY 'password' WITH GRANT OPTION;
* CREATE USER 'slavename'@'10.0.5.12' IDENTIFIED BY 'password';
* GRANT REPLICATION SLAVE ON *.* TO 'slavename'@'10.0.5.12' IDENTIFIED BY 'password' WITH GRANT OPTION;
* FLUSH PRIVILEGES;  

**On u3 enter**
* CREATE USER 'slavename'@'LOCALHOST' IDENTIFIED BY 'password';
* GRANT REPLICATION SLAVE ON *.* TO 'slavename'@'localhost' IDENTIFIED BY 'password' WITH GRANT OPTION;
* CREATE USER 'slavename'@'10.0.5.10' IDENTIFIED BY 'password';
* GRANT REPLICATION SLAVE ON *.* TO 'slavename'@'10.0.5.10' IDENTIFIED BY 'password' WITH GRANT OPTION;
* CREATE USER 'slavename'@'10.0.5.11' IDENTIFIED BY 'password';
* GRANT REPLICATION SLAVE ON *.* TO 'slavename'@'10.0.5.11' IDENTIFIED BY 'password' WITH GRANT OPTION;
* FLUSH PRIVILEGES;  

**Check the status of your Master with the following command**  
* SELECT @@global.gtid_binlog_pos;  
![](https://i.imgur.com/65vRU0C.jpg)  
**Keep the number**  

**On U2 and u3 enter a mysql shell**  

* STOP SLAVE;
* CHANGE MASTER TO MASTER_HOST='10.0.5.10', MASTER_USER='slavename', MASTER_PASSWORD='password', MASTER_PORT=3306, MASTER_CONNECT_RETRY=10, MASTER_USE_GTID=current_pos;  

**On all servers exit the mysql shell and input**  
* mysql_upgrade -u root -p  

**On u2 and u3 enter**  
* mysql -u root -p
* RESET MASTER;
* SET GLOBAL gtid_slave_pos='x-x-x';
* START SLAVE UNTIL master_gtid_pos='x-x-x';
**Replace the Xs with the number you got in the picture**  
![](https://i.imgur.com/65vRU0C.jpg)  

# Setup Django
**All setup on web1 and web2**  
* yum install python34 python34-devel python34-setuptools  
* yum groupinstall 'Development Tools'  
* wget http://dev.mysql.com/get/mysql57-community-release-el7-9.noarch.rpm
* yum install mysql57-community-release-el7-9.noarch.rpm
* yum install mysql-community-server mysql-community-devel
* pip install virtualenv
* virtualenv sec440
* cd sec440/  
* source bin/activate
* pip install mysqlclient
* pip install django
* django-admin startproject mysite
* python manage.py migrate
* python manage.py createsuperuser
* python manage.py runserver
* vim ~/sec440/lib/python3.4/site-packages/django/http/request.py
![](https://i.imgur.com/pzXQwuB.jpg)    
* vim sec440/settings.py  
![](https://i.imgur.com/BAo1Z4v.jpg)   
* python manage.py check  
* python manage.py migrate
* python manage.py createsuperuser  
**On u1 enter the following**  
* CREATE USER 'baxter'@'10.0.5.100' IDENTIFIED BY 'password';
* GRANT ALL PRIVILEGES ON SEC440.* TO 'baxter'@'10.0.5.100' IDENTIFIED BY 'password';
* CREATE USER 'baxter'@'10.0.5.101' IDENTIFIED BY 'password';
* GRANT ALL PRIVILEGES ON SEC440.* TO 'baxter'@'10.0.5.101' IDENTIFIED BY 'password';  
**On web01**
* python manage.py runserver 10.0.5.100:80  
**On web02**
* python manage.py runserver 10.0.5.101:80  
