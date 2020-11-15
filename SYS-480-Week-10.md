## User Provisioning  
You can use the [group-accouts.yml](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/ansible/groups-accounts.yml) playbook to create the new OUs and the new users. You will also need to use the [pw.sh](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/pw.sh) script to create passwords for the new users.   
Run the following command to add passwords to the [test-users.csv](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/ansible/files/test-users.csv) file.  
* ./pw.sh ansible/files/test-users.csv > ~/test-users-pass.csv    

When you run the groups-accounts playbook you will need the path to your test-users-pass.csv file and the new-ou.csv file. You will also need a domain admin username and password. 