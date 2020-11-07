## 8.1  
First you will need to sysprep a windows server 2019 core server.  
Use the following commands to create an admin deployer account  
* $Password = Read-Host -AsSecureString
* New-LocalUser "deployer" -Password $Password
* Add-LocalGroupMember -Group "Administrators" -Member "deployer"  
Use sconfig to set the time zone, set the updates to manual, and install all updates.   
Use the sysprep script and then take a base snap shot  

Use the cloner.ps1 and utility.ps1 to clone the server  
Use the getMAC function in utility to get the mac address
create a static mapping in vyos with the vyos-static-mapping playbook  
Use the windows-networking playbook to change the networking to static, set the hostname, and the local admin password.   
Use the windows-domain playbook to make a new forest  

## 8.2  
Use the create-ou playbook to create the OUs for our domain.  
This will run all commands in powershell  

## 8.3  
Clone a windows-server-gui and put it on BLUE3-LAN  
create a static mapping in vyos with the vyos-static-mapping playbook  
Use the windows-networking playbook to change the networking to static  
Use the domain-joiner playbook to join the server to our domain  
 
## 8.4  
Baseline a windows 10 workstation, useing the same steps as above  
make two clones of this name workstation-1 and workstation-2
use the domain-joiner playbook to join both of these to the domain  
use the windows software playbook to download the software  

## 8.5  
Use the power playbook to set the workstations power setting to high performance  
Use the rdp playbook to allow rdp on vanhalen and the workstations  
