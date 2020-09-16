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
* Make it a 6.5 VM, use Linux Debian 10
* Store it on the second datastore
* 1gb memory and 8gb storage, make it thinly provisioned
* Network adapter 1 connect to VM network 
* Add another network adapter and connect it to the WAN
* Modify cd to point to iso datastore and use vyos and click connect
* turn on VM and login
* type install image and pick defaults and enter password and reboot
* Set interface addresses 
  * set interfaces ethernet eth0 address 192.168.3.43/24
  * set interfaces ethernet eth1 address 10.0.17.2/24
* Set DNS name servers
  * set system name-server 192.168.4.4
  * set system name-server 192.168.4.5
* Set default gateway
  * set protocols static route 0.0.0.0/0 next-hop 192.168.3.250
* Set nat rule
  * set nat source rule 10 outbound interface eth0
  * set nat source rule 10 source address 10.0.17.0/24
  * set nat source rule 10 translation address masquerade
* setup dns forwarding
  * set service dns forwarding allow-from 10.0.17.0/24
  * set service dns forwarding listen-address 10.0.17.2
  * set service dns forwarding system
### Setup Xubuntu 
* Create VM with 3gb memory and 16gb storage and make in thinly provisioned 
* connect datastore file to xubuntu iso
* After installation connect cd-rom to host device
* set ip address to 10.0.17.100 netmask 24, gateway 10.0.17.2 and dns 10.0.17.2