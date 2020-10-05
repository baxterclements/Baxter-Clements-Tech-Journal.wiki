# Redundant Mariadb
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


  