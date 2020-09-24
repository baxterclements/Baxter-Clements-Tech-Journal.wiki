### Sysprep Windows server
* Get ISO from the foster share
* create windows server vm using the ISO
* create default server, **stop once you get to adm password**
* once you get to adm password screen press **ctrl, shift, f3**
* use sconfig to set time, change updates to manual, download all updates, and install vm tools. 
* create adm user  
![](https://i.imgur.com/f1dHt8g.jpg)  
* open PowerShell and enter the following commands  
![](https://i.imgur.com/9U0w1Nv.jpg)  
* use OOBE, check generalize and shutdown

### Active Directory  
* To install ADDS using powershell use the following commands  
![](https://i.imgur.com/ffp91G6.jpg)  
### DHCP
* To install DHCP using PowerShell use the following commands  
![](https://i.imgur.com/5UwRQyE.jpg)  
* Then enter the following to create a scope
**Add-DhcpServerv4Scope -name "Default" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active**  
**Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain baxter.local -DnsServer 10.0.17.4 -Router 10.0.17.2**  
