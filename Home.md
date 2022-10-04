#  ## Task 1: Git/GitHub
* git clone https://github.com/sagarkulkarni1989/Devops_task1.git
* git branch
* mkdir Tasks1
* cd Tasks1/
* touch README.md
* git add .
* git commit -m "added file"
* git push origin main
* git branch dev
* git checkout dev
* touch testfile.md
* git add .
* git commit -m "added file"
* git push origin dev
* git checkout main
* git branch %USERNAME-new_feature
* git checkout %USERNAME-new_feature
* git status
* git log
* touch ./Task1/README.md
* git status
* touch .gitignore
* vim .gitignore    add  .*
* cat .gitignore
* git add .
* git commit -m "added gitignore file"
* git push origin %USERNAME-new_feature
* git checkout sagar-new_feature
* echo "Devops certification" > README.md
* cat README.md
* git restore README.md
* git checkout main
* git merge dev
* git branch delete sagar-new_feature
* git push origin --delete sagar-new_feature

# ## Task 2: AWS Cloud
Task 
1. Done
2. Done 
3. Done 
4. check SSH connection from your host to the created EC2: 
		ssh -i mydevopskey.pem ec2-user@15.207.71.250

5. ping and SSH passed from one instance to another and vice versa. Configure SSH connectivity:
* login to both instances using default username and create user in both instances
* create a user : Create ansadmin
* passwd ansadmin
* sudo su - ansadmin
* ssh-keygen
* ssh-copy-id ansadnin@targetinstance
* ssh ansadmin@target machine public IP

6. Install web server- nginx
* sudo amazon-linux-extras list | grep epel
* sudo amazon-linux-extras enable epel
* sudo yum install epel-release
* sudo yum install nginx
* systemctl start nginx
* systemctl enable nginx
* systemctl status nginx
* nginx -v
* cd /usr/share/nginx/html
* cat /etc/os-release   OS information`
* vim index.html    - Add information`
* hit public ip to browser
((*EXTRA *))
2] Write BASH script for installing web server -nginx
((*installweb.sh*))
#!/bin/bash
echo "installing nginx on server"
yum install epel-release -y
yum install nginx -y
systemctl enable nginx
systemctl start nginx
echo -e "Hello World" > /usr/share/nginx/html/index.html
echo " os version is: $(cat /etc/*-release)" >> /usr/share/nginx/html/index.html

# ## Task 3: Terraform/IaC introduction
* Not done
## Task 4: Docker
((*TASKS1:*)) bash script for installing Docker

**dockerinstallation.sh**
(({#!/bin/bash}))
(({echo "installing docker on server"}))
(({yum install docker -y}))
(({service docker start}))
(({versioninfo=$(docker --version)}))
(({echo "docker version $versioninfo"}))
 
((*TASK 2:*)) docker container "hello world". 
docker pull hello-world
docker images
docker run --name firsthello hello-world
docker container prune

EXTRA 2.1 , 3.1 , 3.1.1, 3.2 
**Dockerfile**
FROM ubuntu
ARG  DEBIAN_FRONTEND=noninteractive
env DEVOPS="test"
RUN apt-get update
RUN apt-get -y install apache2
RUN apt-get update
RUN apt-get -y install apache2-utils
#RUN apt-get clean
EXPOSE 80
COPY index.html /var/www/html
ENTRYPOINT ["./webpage.sh"]
ENTRYPOINT ["apache2ctl"]
CMD ["-DFOREGROUND"]

((*keep webpage.sh in same location *))
#!/bin/bash
echo "<html><head><title>Exadel -Task4</title></head><body><h1>DEVOPS: $DEVOPS <h1></body></html>" > /var/www/html/index.html
apachectl -DFOREGROUND 
((*build the image *))
docker build -t webserver .
docker images
((*Container creation*))
docker run -itd --name firstweb -p 80:80 webserver
docker exec -it 5776e409283c /bin/bash

TASK 4 Push your docker image to docker hub
docker build -t sagarkulkarni1989/webserver:v1 .   <new image build>
docker push sagarkulkarni1989/webserver:v1   
docker tag webserver2 sagarkulkarni1989/webserver:v1  <existing images>
 
((*Task 5 create a docker-compose file*))

vi docker-compose.yml

version: '3.9'
services:
  apache2:
    image: sagarkulkarni1989/webserver:v1
    container_name: my-apache-app
    ports:
    - '8081:80'
      #volumes:
      #- ./website:/usr/local/apache2/htdocs
  java:
    image: bitnami/java:latest
    command: "java -jar package.jar"
    volumes:
    - .:/app
  db:
    image: mysql
    command: --default-authentication-plugin=mysql_native_password
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: example

docker compose up
               
**Task 5: Ansible for beginners**
TASK: Ansible setup
	1] AWS EC2 instance : 3 
on control node 
	sudo amazon-linux-extras install ansible2
	Create a user in 3 instances 	
	useradd ansadmin  (applicable for all instances )
	passwd ansadmin   (applicable for all instances ) 
	sudo su - ansadmin
	ssh-keygen
	ssh-copy-id ansadmin@172.31.36.192
	update hosts file with ip details of node machines
	validation : ansible all -m ping
	ansible all -m ping -i hosts

**EXTRA 1: installation.yml**
---
- hosts: all
  become: yes
  tasks:
  - name: Install docker.
    shell: "yum install docker -y"
  - name: Start docker service
    service:
      name: docker
      state: started
      enabled: yes
  - name: Test Docker with hello world example
    shell: "docker run hello-world"
    register: hello_world_output
  - name: wordpress installation
    shell: "docker run --name some_wordpress -p 8080:80 -d wordpress"
**Task 6: Jenkins. Automate, Manage and Control**
* TASK 1 and 2 
* AWS account 
* get one amazon linux machine 
* sudo su -
* yum install docker -y
* docker --version 
* service docker start
* service docker status
* docker pull  jenkins/jenkins:lts
* docker images 
* docker run -u 0 -d -p 8080:8080 -p 50000:50000 -v /data/jenkins:/var/jenkins_home jenkins/jenkins:lts   (The easy fix it to use the -u parameter. Keep in mind this will run as a root user (uid=0))


![image](https://user-images.githubusercontent.com/46215433/193639803-02c674b0-10d5-42d7-8da6-290f8e2cc5f9.png)
![image](https://user-images.githubusercontent.com/46215433/193639828-27745795-25b2-4a48-9a4d-db79b4fef133.png)
![image](https://user-images.githubusercontent.com/46215433/193639968-f043762d-ce53-467b-889e-75a767d89c27.png)
![image](https://user-images.githubusercontent.com/46215433/193640115-87805e57-0d19-4dab-af04-eb66498e9df1.png)
* Steps : New item - <name of the job> Select freestype project - Bud steps - Execute shell   date -u
Execute job : 

EXTRA 2 Create an ansible playbook, which will deploy Jenkins.
---
- hosts: kubernetes
  become: yes
  tasks:
  - name: Install jenkins docker image
    shell: "docker run -u 0 -d -p 8080:8080 -p 50000:50000 -v /data/jenkins:/var/jenkins_home jenkins/jenkins:lts"

**Task 7: Logging & Monitoring**
