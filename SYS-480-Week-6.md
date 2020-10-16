## AD as SSO
In vcenter go to administration and under single sign-on click configuration  
![](https://i.imgur.com/fFGikLd.jpg)  
![](https://i.imgur.com/fq3KDf2.jpg)  
click edit and change maximum life time to 0  
go to active directory domain  
click join domain and enter the domain and user and password and click join  
reboot vcenter server  
go to identity sources  
pick active directory and machine account  
set active directory as default  
go to users and groups  
find administrator and click add members  
swap to baxter.local and search for domain admins  


## Script  
[Cloner.ps1](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/cloner.ps1) 

