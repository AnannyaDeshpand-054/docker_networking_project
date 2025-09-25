# docker_networking_project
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


**3. create Images of flask application and mysql:**
 - make a directory called projects
 - clone flask project in that folder
   ```
   mkdir projects
   cd projects
   git clone https://github.com/LondheShubham153/two-tier-flask-app.git
   ```
- craete image of flask application using docker file
  ```
  docker build -t two-tier-backend .
  docker images
  ```

- create mysql image using docker pull command
  ```
  docker pull mysql
  docker images
  ```

**4.Create a network:**
 - create a network called my_network
   ```
   docker network create my_network -d bridge
   docker network ls
   ```
   This network will enable both the containers to access each other and establish a communication.

**5.Create a docker volume:**
  - create a volume called mysql-data
```
  docker volume create mysql-data
  docker inspec mysql-data
```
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


**7. Check if application works:**
  - check http://<public-ipaddress>:5000
  - insert some data
  - check if database is updated
    ```
     docker exec -it mysql bash
    ```
 - check database
   ```
     show databases;
     use devops;
   ```
- check if databse is updated
  ```
    select * from messages;
  ```

  

  
   
