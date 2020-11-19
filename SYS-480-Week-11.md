## Setup 
You will need to run these commands to get everything needed  
* adduser baxter
* usermod -aG sudo baxter
* snap install code --classic
* apt update
* apt install python3-pip
* apt install boto boto3 awscli
* pip3 install boto boto3 awscli

You will then need to create a new directory and file  
* mkdir ~/.aws
* cd .aws
* vim credentials  
Copy and paste the info from here in to the file  
![](https://i.imgur.com/daBYbhG.jpg)  

## aws set up
run these commands
* aws configure
Hit *enter enter* then *us-east-1* then *json*  
* aws sts get-caller-identity  

You will need to create a key pair
* ssh-keygen

push key to AWS
* aws ec2 import-key-pair --key-name deployer-key --public-key-material fileb:///home/baxter/keys/deployer-key.pub  

Then create a security group and add rules  
* aws ec2 create-security-group --group-name 480SecurityGroup --description "Courtesy of AWS-CLI"  
* aws ec2 authorize-security-group-ingress --group-id sg-0c1490e7c93de1d3c --protocol tcp --port 22 --cidr 0.0.0.0/0
* aws ec2 authorize-security-group-ingress --group-id sg-0c1490e7c93de1d3c --protocol tcp --port 443 --cidr 0.0.0.0/0
* aws ec2 authorize-security-group-ingress --group-id sg-0c1490e7c93de1d3c --protocol tcp --port 80 --cidr 0.0.0.0/0

Spin up an instance
* aws ec2 run-instances --image-id ami-0885b1f6bd170450c --instance-type t2.micro --count 1 --subnet-id subnet-30c8837d --key-name deployer-key --security-group-ids sg-0c1490e7c93de1d3c  

# ansible
* apt install ansible -y  

For these commands make sure you download the [AWS-ansible](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/tree/master/480/AWS-Ansible) files and are in the folds they are saved to  

add your keys to memory  
* eval $(ssh-agent -s)
* ssh-add /home/baxter/keys/deployer-key

use [awshost.txt](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/AWS-Ansible/awshost.txt) and ping  
* ansible aws -m ping -i awshost.txt

then run the [nginx.yml](https://github.com/baxterclements/Baxter-Clements-Tech-Journal/blob/master/480/AWS-Ansible/nginx.yml) playbook
* ansible-playbook -i awshost.txt -u ubuntu nginx.yml
