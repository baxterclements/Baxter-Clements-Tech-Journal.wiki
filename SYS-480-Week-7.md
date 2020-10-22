## Creating a Virtual Network and portgroup with Powercli
You can use the utility script [HERE](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/utility.ps1)if you don't want to use the commands.  
* $switchname = vyos.1.3.base.f20
* $esx_host = Get-VMHost -name super3.cyber.local
* $vswitch = New-VirtualSwitch -VMHost $esx_host -name $switchname
* New-VirtualPortGroup -VirtualSwitch $vswitch -name $switchname

## Cloner  
The customized cloner script and the json file can be found [HERE](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/tree/master/480)  
Use the script and the json file to create fw-blue3 to put on your new virtual network 

## Change Network Adapter  
You can use the [utility.ps1](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/utility.ps1) file to create a function to do this or you can use the commands.  

* $vmname = "fw-blue3"
* $vm = get-vm -name $vmname
* $interfaces = $vm | Get-NetworkAdapter 
* $netname = "BLUE3-LAN"
* $interfaces[1] | Set-NetworkAdapter -NetworkName $netname  
You can also use the untility.ps1 file to get the IP from the first adapeter   

## Installing Ansible
* sudo apt install ansible sshpasss python3-paramiko  

## Ansible Playbooks
All anisble file can be found [HERE](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/tree/master/480/ansible)  
You should add the ansible.cfg file to allow you to connect via ssh without a key.  
**Also make sure you snapshot your VM before running these playbooks so you don't mess up your VM**
Run this command to allow you to ssh onto your fw-blue3  
* set service ssh listen-address 0.0.0.0
* commit
