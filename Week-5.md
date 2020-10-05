**Select u1 to be master, on that server run the following commands**  
* nano /etc/mysql/mariadb.conf.d/50-server.cnf  
Picture    
Picture   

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
* 
* 