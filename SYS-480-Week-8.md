## Centos setup  
* Use the cloner.ps1 script to make 3 linked clones of the centos base vm.
* use the setNetwork function to change the network to BLUE3-LAN
* Use the getIP function and add the ips and hostnames to the ansible_provision_7.txt file.  
* on xubuntu-wan run **ssh-keygen** to create a key pair  
* Run **eval $(ssh-agent)** Then **ssh-add** 
* Use the [push-public-key.yml](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/ansible/push-public-key.yml) to push the key to your centos vms  
* use [centos-networking.yml](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/ansible/centos-networking.yml) to change the networking to static  
* you will need [ansible_provision_7_networking.txt](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/ansible/ansible_provision_7_networking.txt) and [ifcfg-script.j2](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/ansible/files/centos/ifcfg-script.j2) for those playbooks to work.  

## xubuntu setup
* Use the cloner.ps1 script to make 2 linked clones of the xubuntu base vm.
* use the setNetwork function to change the network to BLUE3-LAN
* Use the getIP function and add the ips and hostnames to the ansible_provision_7.txt file.
* Use [push-public-key-ubuntu.yml](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/ansible/push-public-key-ubuntu.yml) to push the public key to your ubuntu vms  
* Use [xubuntu-networking.yml](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/ansible/xubuntu-networking.yml) to change the networking to netplan and set up a static ip  
* you will need [ansible_provision_7_networking.txt](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/ansible/ansible_provision_7_networking.txt) and [ifcfg-script-ubuntu.sh](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/ansible/files/ubuntu/ifcfg-script-ubuntu.sh) for those playbooks to work.   