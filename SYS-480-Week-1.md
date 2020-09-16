### Setup of IPMI and ESXi  
* On IPMI add a virtual cd-rom and mount the VMware iso
* Reboot ESXi and open the virtual keyboard and hit f11 to get into the boot menu.  
* Select the Virtual cd-rom and that will open the installer  
* Wipe out the old OS and select the defaults till the password screen  
* Choose and strong root password  
* start the installer and then reboot  
* Log into ESXi
* Set IP address and remove DHCP
* set the hostname to super3
* set the DNS servers to 192.168.4.4 and 192.168.4.5  
* apply changes and hit esc
* go to https://super3.cyber.local/
* create new datastore called datastore2-super3
* rename other datastore to datastore1-super3
### Setup ISO directory, and vswitch groups
* Use the larger datastore and create a directory called ISOs
* upload vyos and Xubuntu from the file share 
* go to networking
* create a virtual switch called 480-wan and remove the uplink
* create a virtual switch called 480-lan and remove the uplink
* go to port groups and create port groups for both 480-wan and 480-lan
### Setup vyos
* Go to virtual machines and create a VM called 480-fw3
* Make it a 6.5 vm, use Linux Debian 9
* Store it on the second datastore
* 1gb memory and 8gb storage, make it thinly provisioned
* Network adapter 1 connect to vm network 
* Add another network adapter and connect it to the WAN
* Add another network adapter and connect it to the LAN
* Modify cd to point to iso datastore and use vyos and click connect
* turn on vm and login
* type install image and pick defaults and enter password and reboot

### Setup Xubuntu 
