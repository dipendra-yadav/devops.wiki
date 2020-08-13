# **Docker**
### Why Docker is required? and  How containerization solves the problem in Dev ops?



## **Repositories**








* https://hub.docker.com/u/yadavdipendra

* https://hub.docker.com/r/yadavdipendra/hello-world-java

* https://hub.docker.com/r/yadavdipendra/hello-world-python

* https://hub.docker.com/r/yadavdipendra/hello-world-nodejs






## **Commands**
```java
docker --version 

#run container
docker run -p 5000:5000 yadavdipendra/hello-world-python:0.0.1.RELEASE  
docker run -p 5000:5000 yadavdipendra/hello-world-java:0.0.1.RELEASE 
docker run -p 5000:5000 yadavdipendra/hello-world-nodejs:0.0.1.RELEASE 

#run container-detached Mode-Logs
docker run -d -p 5000:5000 in28min/hello-world-nodejs:0.0.1.RELEASE   //detached Mode
docker logs 04e52ff9270f5810eefe1f77222852dc1461c22440d4ecd6228b5c38f09d838e<<id of the container>>
docker logs 04e5
docker logs  -f 04e5 //terminal will tried to the  Log

#Images
docker images  
docker images ls 
docker container ls -a      //all the containers even which are exit
docker container stop f708b7ee1a8b <<container -ID>>
docker prune //stop all the exit containers
docker pull mysql     //pull the image
docker search mysql  
docker image history <<image-name>>
docker image history <<image-id>>
docker image inspect <<image-id>> //details about image
docker image remove mysql
docker image remove <<image-Name>>
docker image rm <<image-Id>>     //removes the images from Local not from Hub.


#containers
docker container run -d -p 5000:5000 <<Image-Name>>   //detached Mode
docker container ls -a                //show containers
docker container rm 3e657ae9bd16     //remove the container
docker container stop  <<container-Id>>  //stop the container
docker container pause 832
docker container unpause 832
docker container kill   //kill vs stop(gracefully)?
docker container inspect e657ae9bd16 



#system
docker system



# build Images
docker build -t <<image-Name>> //build an Image
docker run -p 5000:5000 -d  <<image-Name>>
docker history e66dc383f7a0
docker push <<docker-Id/Repo-Name>>

docker run -d -p 8000:8000 --name=currency-exchange     //run an Image/container while giving the name to the container
````



































