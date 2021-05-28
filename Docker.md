## What is Docker?
Docker is a popular software for containerizing applications.

## What is Containerization?
Checkout this video: [Containerization Explained](https://www.youtube.com/watch?v=0qotVMX-J5s)

## Why Do We Use Docker?
If you watched the video above on containerization, then you probably already know the answer to this. The why, though, isn't too complex. Docker allows us to solve the problem of creating code in one environment and it then breaking when deployed to a new environment. By containerizing our code with all of its dependencies we can run the exact same setup on essentially any environment we want.

## How do I Docker?
Glad you asked! There are lots of great resources for learning Docker. We recommend this Docker tutorial: [Docker Tutorial for Beginners - A Full DevOps Course on How to Run Applications in Containers](https://www.youtube.com/watch?v=fqMOX6JJhGo)

**We highly recommend you do the interactive labs along with the tutorial: https://kodekloud.com/p/docker-labs**

### What You'll Learn
* Docker overview 2:35 
* Container vs Virtual Machine 9:25
* Container vs image 13:07
* Getting started 15:10
* Install docker 16:58
* Docker commands 21:00
* Labs 29:00
* Run docker 33:12
* PORT mapping  36:30
* Volume mapping 39:32
* Docker environment variables 42:19
* Docker images 44:10
* Docker CMD vs ENTRYPOINT 51:38
* Docker networking 58:37
* Docker storage 1:03:57
* Docker compose 1:16:27
* Docker registry 1:34:50
* Docker engine 1:39:38
* Resource sharing between host and containers 1:44:40
* Docker on Windows 1:46:18
* Docker on Mac 1:53:22
* Docker swarm 1:59:25
* Overview of Kubernetes 2:03:20

**There are also several paid courses you can purchase.** In particular ["Docker & Kubernetes - The Practical Guide"](https://www.udemy.com/course/docker-kubernetes-the-practical-guide/) by Maximilian Schwarzmuller on Udemy is a great course with 23.5 hours of in depth content. 

## Useful Docker Commands
#### List Docker Containers
`docker ps` --> list running containers             
`docker ps -a` --> list running and exited containers               
`docker ps -aq` --> list IDs of running and exited containers           

#### List Docker Images
docker images --> list all images          
docker images -q --> list IDs of images            

#### Remove Docker Containers
`docker rm <id or name>` --> remove single, non-running, container by name or ID        
`docker rm -f <id or name>` --> force remove running container by name or ID          
`docker rm -f $(docker ps -aq)` --> force remove all running containers by IDs       

#### Remove Docker Images
`docker rmi <id or name>` --> remove image by name or ID as long as no running containers using image          
`docker rmi -f <id or name>` --> force remove image even if there's a running container using the image      
`docker rmi -f $(docker images -q)` --> force remove all images by IDs

#### Build Images
`docker build <dockerfile/directory>` i.e. docker build .         
`docker build -t <give name/tag>` .

#### Start Containers
`docker run <image>` --> initial way to spin up container based on an image         
`docker start <id or name>` --> start a stopped container by name or ID         
`docker start $(docker ps -q)` --> start all containers by IDs

#### Stop Containers
docker stop < d or name > --> stop a running container by name or ID         
docker stop $(docker ps -aq) --> stop all containers by IDs

#### Network
`docker network create <name>`         
`docker network ls` --> see all networks           
`docker network inspect <network>` --> see specifics of network            
`docker network rm <network>` --> remove network

#### Volumes
`docker volume ls`          
`docker volume prune` --> removes all volumes **WARNING!!!!**

#### Logs
`docker logs <container name>` --> outputs all logs at time of command              
`docker logs -f <container name>` --> follows the logs and outputs to terminal as logs are written to the container

#### Flags
`docker run --name <give name> <image>` --> give the container a name      
`docker run -p <PORT>:<PORT> <image>` --> map a open port to expose port on container i.e. 8000:8080           
`docker run -d <image>` --> start container in detached mode         
`docker run --rm <image>` --> container will automatically be removed when stopped        
`docker run -v <volume> <image>` --> used for declaring volumes/bind mounts     
`docker run -e <ENV Var>=<ENV Var Val>` --> run with environment variables        
`docker run -it <image>` --> create interactive terminal upon start up        
`docker run --network=<network> <image>` --> create container and add it to the defined network.

### Examples:

#### Dockerfile for Building Image
```
FROM node:latest AS builder

WORKDIR /app

COPY ./package.json package-lock.json  ./

RUN npm ci

COPY tsconfig*.json ./

COPY src src

RUN npm run build

RUN rm -rf node_modules/public-encrypt/test/

FROM registry.il2.dsop.io/platform-one/devops/pipeline-templates/base-image/harden-nodejs12:12.19.0

COPY --from=builder /app /app

WORKDIR /app

EXPOSE 8080

USER appuser
CMD ["npm", "run", "start"]

```

#### Container Creation
```
docker run --name $SERVER -p $PORT:$PORT \
  -e MONGO_INITDB_ROOT_USERNAME=$USERNAME \
  -e MONGO_INITDB_ROOT_PASSWORD=$PASSWORD \
  -d mongo:latest
```
