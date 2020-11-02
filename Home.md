Welcome to the MuleSoft-CICD wiki!
***

This is a demo of lifecycle dev/test/automate/deploy ... of a mule application.

It should include:
* Git
* Jenkins: jenkinsfile
* Ansible
* Docker : docker-compose, Dockerfile
* AWS
* MuleSoft

### Git

### Jenkins
docker run --name myjenkins -p 8080:8080 -p 50000:50000 -v volume1:/var/jenkins_home jenkins 

### Docker-compose
* A Website microservice (php api) calls Product ms (python api)
* Each ms runs in a docker
* Each ms has a folder under a main common folder
* Docker-compose configures the 2 services for build and run via a docker-compose.yml file
* docker-compose.yml:
version: "3.8"
services:
  product-service:
    build: ./product
    volumes:
      - ./product:/usr/src/app
    ports:
      - 5000:80

 
  
