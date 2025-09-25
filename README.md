# docker_networking_project
This project demonstrates a **two-tier application** setup using Docker.  
It consists of:

- **Backend Application Container** (Flask/Django/Node.js – customizable)
- **MySQL Database Container**

The containers communicate through a **custom Docker network**, and **persistent storage** is achieved using Docker volumes.

## **Project Architecture**
+-------------------+ +--------------------+
| Backend App | <------> | MySQL Database |
| (Flask/Django) | Net | (Persistent DB) |
+-------------------+ +--------------------+
| |
| |
Exposed on :5000 Volume : mysql-data

**1. Create a ubuntu EC2 instance on AWS:**
  - provide name to your instance (docker_network)
  - select AMI ubuntu (operating system)
  - select key pair
  - slect VPC
  - configure security group (keep ports 80,22,5000,3306 open)
  - configure storage capacity (15GiB)
  - launch instance

 <img width="1581" height="322" alt="image" src="https://github.com/user-attachments/assets/66d4afa4-7f0d-4a2f-b873-dd2ff5535e8e" />

**2. Install docker in Instance:**
- SSH into your instance
- run these commands
```
 sudo apt-get update -y
 sudo apt-get docker.io
 sudo usermod -aG docker $USER
 newgrp docker
 docker ps
```
<img width="685" height="90" alt="image" src="https://github.com/user-attachments/assets/7495c652-b09e-459f-9f82-60f317816829" />


**3. create Images of flask application and mysql:**
 - make a directory called projects
 - clone flask project in that folder
   ```
   mkdir projects
   cd projects
   git clone https://github.com/LondheShubham153/two-tier-flask-app.git
   ```
   <img width="1550" height="186" alt="image" src="https://github.com/user-attachments/assets/718ef034-3f02-4c0b-bc28-3511786d8688" />

- craete image of flask application using docker file
  ```
  docker build -t two-tier-backend .
  docker images
  ```
<img width="881" height="395" alt="image" src="https://github.com/user-attachments/assets/a0357a94-f36c-4f39-aa62-0a1341c3d604" />

<img width="671" height="171" alt="image" src="https://github.com/user-attachments/assets/9bedeffa-c9c0-4fb4-8e91-e71614913f0a" />

- create mysql image using docker pull command
  ```
  docker pull mysql
  docker images
  ```
<img width="771" height="460" alt="image" src="https://github.com/user-attachments/assets/fa89add4-4baf-47e0-abb7-9fbf8b58d58f" />


**4.Create a network:**
 - create a network called my_network
   ```
   docker network create my_network -d bridge
   docker network ls
   ```
   <img width="895" height="210" alt="image" src="https://github.com/user-attachments/assets/1b7cad9d-73ec-4cbd-8781-16b37c77506b" />

   This network will enable both the containers to access each other and establish a communication.

**5.Create a docker volume:**
  - create a volume called mysql-data
```
  docker volume create mysql-data
  docker inspect mysql-data
```

<img width="817" height="429" alt="image" src="https://github.com/user-attachments/assets/d8f1e846-283d-401f-bcaa-8803dfa8122c" />

This docker will keep your application data persistent.
Your data won't be lost even if container gets down or deleted

**6. Create containers:**
  - create mysql container
     - run in detach mode (-d)
     - provide name (mysql)
     - attach with network (my_network)
     - attach will volume (mysql-data)
     - configure environment variables
 ```
   docker run -d -p 3306:3306 \
       --name mysql \
       --network my_network \
        -v mysql-data:/var/lib/mysql \
        -e MYSQL_ROOT_PASSWORD=root \
        -e MYSQL_DATABASE=devops mysql
   docker ps
```
<img width="1832" height="150" alt="image" src="https://github.com/user-attachments/assets/f02d2422-6b92-4631-9d3d-73dec0aafd3f" />

 - create flask application container
     - run in detach mode (-d)
     - provide name (two-tier-backend)
     - attach with network (my_network)
     - configure environment variables
```
  docker run -d -p 5000:5000 \
          --name two-tier-backend \
          --network my_network \
          -e MYSQL_HOST=mysql \
          -e MYSQL_USER=root \
          -e MYSQL_PASSWORD=root \
          -e MYSQL_DB=devops two-tier-backend
  docker ps
```
<img width="1896" height="181" alt="image" src="https://github.com/user-attachments/assets/7ada70ec-2760-4443-8034-5e6bc8b82f3d" />



**7. Check if application works:**
  - check http://<public-ipaddress>:5000
  - - insert some data
   
    ![WhatsApp Image 2025-09-25 at 20 04 38_68f46175](https://github.com/user-attachments/assets/9211cebf-1d73-4c60-8134-158663bd2003)

  - check if database is updated
    ```
     docker exec -it mysql bash
    ```
 - check database
   ```
     show databases;
     use devops;
   ```
![WhatsApp Image 2025-09-25 at 20 06 27_db7c348f](https://github.com/user-attachments/assets/8f0d1eea-3ff3-474c-b65c-c73b888c4695)

   
- check if databse is updated
  ```
    select * from messages;
  ```
![WhatsApp Image 2025-09-25 at 20 06 47_161466c8](https://github.com/user-attachments/assets/91e68610-14cc-4a47-98ed-9a9aa06e814b)

  

  
   
