# Introduction

Docker is an open source software project, a lightweight virtual technology that adds a layer of virtualized containers to the original operating system, with applications as its core. Unlike a virtual machine, which takes the operating system as the core and needs to include its own operating system, Docker shares the kernel with the host, which is superior to virtual machines in terms of saving time and space for deployment.

![Containers vs VMs](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/90ad7240-bcc2-469f-b42c-9f7b616ae69f)

In addition to the presence or absence of the operating system, the virtual machine will remain open even when no application is running, and the Docker container will automatically stop after the application ends.

### Advantages

* Low cost.
* The environment is easy to set up and the development environment is unified.
* Avoid problems caused by different execution environments.

### Disadvantages

* There are still hidden dangers in safety.
* The kernel is shared, so it is not isolated in a substantial sense.
* Lack of storage space like a virtual machine disk.
* Not all applications are suitable for packaging.

## Image and Container

### Image

* Templates for reproducible container generation.
* Layered architecture.
* Read-only nature.
* Pull images from DockerHub.
* Use DockerFile to customize.

### Container

* Entity started based on image.
* Containers are isolated and do not conflict with each other.
* Add a writable layer on top of the image.

### Layered Architecture

![Layered Architecture](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/701ab072-9465-47c6-a760-98dc3eadec7a)

### Image Layer

![Image Layer](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/3cc733db-cb7f-4030-bcdf-ac696ced7078)

## Volume

* The container does not have its own disk like a virtual machine, and once it disappears, the data will disappear with it.
* Volume is a data retention method provided by Docker.
* Map the specified path in the container to the specified path on the host.
* You can use the docker command to create a volume managed by docker or specify the host path by yourself.

![Volume](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/2c34ba68-a8f2-4803-af13-c11cacbc83f3)

## Network

Enable container to container or container to host to communicate with each other.

### Bridge

* Default web interface.
* Enables the container to connect to the host or other containers.
* Use `docker run -p hostPort:targetPort` to connect the port of host and container.
* Use `docker network create -d bridge` to customize the bridge.

![Bridge Networks](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/e51a8e94-cc91-4e02-9366-a8853caee985)

### Host

* Share the network with the host.
* Canceled the isolation of the container on the network.
* It can only be used on Linux systems.

### Maclvan

* The network card must be turned on promiscuous mode before use.
* Set multiple mac addresses or ip on the physical network card to assign to the container.
* Allow applications that can only use physical network cards to work normally.

![Maclvan Networks](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/14f579ef-da09-4cb4-8bb9-dd6d41fa8862)

### Overlay

* Enable containers between different hosts to communicate with each other.
* [Docker Swarm](#docker-swarm).

![Overlay Networks](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/ccf7a497-40b1-4a26-97e0-f3e7536bad71)

### Network Between Different Containers on the Same Node

For the transmission between different containers on the same node, it basically relies on Linux Bridge to help. Forwarding Table is used to determine how to transmit packets, and iptables is used to determine whether packets can pass.

By default, Docker will let iptables intervene in the processing of Linux Bridge. At the same time, it adopts a whitelist mechanism. If it does not meet the rules, it will be discarded. However, Docker’s approach here is to add relevant rules to open up the packet connection.

![Network Between Different Containers on the Same Node](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/20d1d6f4-763c-4338-a8d3-7733838e6cf0)

### Containers Access the External Network

![Containers Access the External Network1](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/81c598c5-e76f-4078-a0f0-653cfd105523)

Through Source Network Address Translation (SNAT), we can let the external network know how to send the packet back to our host, and then the Kernel in the host will transfer the packet back to the container.

When Docker is installed, the default iptables firewall will be set as a whitelist mechanism, and packets without descriptions will be discarded, so we can modify it to a blacklist mechanism, or add a new rule to allow container packets to connect to the outside world.

![Containers Access the External Network2](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/e38f4453-dbdd-4a59-945c-b684020c3cb2)

### External Network Access Containers

The strategy to be adopted here is Destination Network Address Translation (DNAT), which modifies the destination address of the packet.

![External Network Access Containers](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/0d71e507-e794-40c4-876e-b337e0fbd649)

## Docker Swarm

* Manage containers on multiple hosts.
* Automatically expand or reduce the number of containers.
* Divide traffic.

It regards each host as a node, and nodes are divided into the following two types:

* Manager: Control workers, message synchronization, and assign tasks.

  One of the managers is responsible for performing the above work. Once the leader fails, the other managers will use the [Raft Consensus Algorithm](http://thesecretlivesofdata.com/raft/) to elect a new leader to maintain the operation. The number of failures tolerated by the manager is (n-1)/2, so the official recommended number of managers is odd number.

* worker: Execute the service.

![Docker Swarm](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/011124b0-e216-4b07-a1c0-946d0ba16e34)

# Operations

![Operations](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/96fd9ca2-700b-4d81-ac0f-56ebfecdd522)

## Image

* List all images.

  ```bash
  docker image ls
  ```

* Download the image from Docker Hub.

  ```bash
  docker pull IMAGE
  ```

* Upload the image.

  ```bash
  docker push IMAGE
  ```

* Delete the image.

  ```bash
  docker rmi IMAG
  ```

## Container

* List containers, including stopped ones, -a means all, which is optional.

  ```bash
  docker ps -a
  ```

* Create the container.

  ```bash
  docker create CONTAINER
  ```

* Start the container.

  ```bash
  docker start CONTAINER
  ```

* Stop the container.

  ```bash
  docker stop CONTAINER
  ```

* Delete the container.

  ```bash
  docker rm CONTAINER
  ```

* Make the container execute the command. If you want to execute the terminal interface such as /bin/bash, you need to add `-it` after exec.

  ```bash
  docker exec CONTAINER COMMAND
  ```

* Copy files from host to container, or reverse operation, usage is similar to scp.

  ```bash
  docker cp FILE CONTAINER:PATH
  ```

* Create and run the container.

  ```bash
  docker run [OPTION] IMAGE
  ```

  OPTION are as follows:

  * -i: Keep stdin open.
  * -t: Gives the terminal interface.
  * -v: Volume.

    * VOLUME:targetPATH
    * hostPATH:targetPATH

  * -p: Port forwarding.

    * hostPORT:targetPORT

  * -d: Detach means background execution.
  * -e: Set environment variables.
  * --rm: Container is automatically deleted when it stops.
  * --name: Name the container.

## Volume

* List all volumes.

  ```bash
  docker volume ls
  ```

* Create the volume.

  ```bash
  docker volume create VOLUME
  ```

* Delete the volume.

  ```bash
  docker volume rm VOLUME
  ```

## Network

* List all networks.

  ```bash
  docker network ls
  ```

* Create the network.

  ```bash
  docker network create NETWORK
  ```

* Delete the network.

  ```bash
  docker network rm NETWORK
  ```

* Connect the container to the network.

  ```bash
  docker network connect NETWORK CONTAINER
  ```

## Docker Registry

* Build the image file, and then add tags specially for the image file.

  ```bash
  docker build --tag TAG PATH | URL | -
  ```

* Tag the image file to belong to a repository.

  ```bash
  docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
  ```

* The image file is uploaded to the repository.

  ```bash
  docker push NAME[:TAG]
  ```

## Other

* You need to log in before pushing the image, and there is also a logout.

  ```bash
  docker login
  ```

* Display detailed information about docker objects.

  ```bash
  docker inspect OBJECT
  ```

* View version.

  ```bash
  docker --version
  ```

* Get the output message of the container.

  ```bash
  docker logs -f CONTAINER
  ```

## DockerFile

### Keywords

* FROM: Set the base image.
* RUN: Execute commands.
* WORKDIR: Set the working directory.
* COPY/ADD: Copy the file into image.
* ENV: Set environment variables.
* EXPOSE: Open ports for other containers.
* CMD/ENTRYPOINT: Executed when the container is started.
* VOLUME: Create mount points locally or from other containers.

### Examples

The following two examples are the images of the web server and the database MySQL, which are connected in series to form a small website.

#### Django Web Server Image

```yml
FROM python:3.8

RUN apt-get update 

WORKDIR /usr/src/app 

COPY /DataBaseProject/ .
RUN pip install -r requirements.txt

CMD python manage.py runserver 0.0.0.0:8000
```

#### MySQL Server Image

```yml
FROM mysql

ENV MYSQL_ROOT_PASSWORD=0000 \
    MYSQL_DATABASE=DBproject

ADD /DataBaseDDL/* /docker-entrypoint-initdb.d

EXPOSE 3306
```

### Build Command

```bash
docker build -t IMAGE -f FILE PATH
```

* -t: Define the image name.
* -f: Dockerfile name.

### Differences in Usage Between Shell and Exec

The shell format is the direct description format of RUN command arg1 arg2 arg3, while Exec is wrapped with [], and each parameter is described separately, such as RUN ["command", "arg1", "arg2", "arg3"] etc.
It is recommended that RUN commands should be in Shell format and CMD/ENTRYPOINT should be in EXEC format.

## Docker Compose

Write a YAML file to define multiple containers, and you can start or delete all containers with a single line of command, instead of executing them one by one.

### Keywords

* version: Different versions of docker support different compose versions. [See more](https://docs.docker.com/compose/compose-file/).
* service: Set the service name.
* network: Set the network name to use.
* volume: Set the volume.

  * hostPath:targetPath
  * volumeName:targetPath

* port: Port forwarding, unnamed hostPort will be randomly assigned.

  * hostPort:targetPort
  * targetPort

* healthcheck: Check if the container is alive. [See more](https://docs.docker.com/compose/compose-file/compose-file-v3/#healthcheck).
* restart: Under what conditions can restart. There are four options. [See more](https://docs.docker.com/compose/compose-file/compose-file-v3/#restart).

  * no
  * always
  * on-failure
  * unless-stopped

* depends_on: Set the startup sequence, it will start after the specified service starts.
* command: The command executed after the container is created.
* build: Get the location of the DockerFile.

### Example

```yml
version: "3.9"

services:
  db:
    image: barry0310/my_mysql
    networks:
      - backend
    volumes:
      - db_vol:/var/lib/mysql
    healthcheck:
      test: mysqladmin ping -h localhost -p0000
      interval: 10s
      timeout: 5s
      retries: 3
    restart: on-failure

  web:
    image: barry0310/my_django
    networks:
      - backend
    ports:
      - "80:8000"
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: curl -f localhost:8000
      interval: 5m
      timeout: 5s
      retries: 3
    restart: on-failure

volumes:
  db_vol:
networks:
  backend:
```

### Commands

* Start up.

  ```bash
  docker-compose -p NAME up -d
  ```

* Remove.

  ```bash
  docker-compose -p NAME down
  ```

  * -p: Project name.
  * -d: Detach, otherwise the default will run out of the execution log.

## Docker Swarm

* Start Docker Swarm.

  ```bash
  docker swarm init
  ```

* Deploy the stack from a compose file.

  ```bash
  docker stack deploy --compose-file Compose STACK
  ```

* Check the list of services.

  ```bash
  docker service ls
  ```

* Remove the service directly, regardless of whether the service is part of a stack or not.

  ```bash
  docker service rm SERVICE
  ```

## References

* [Docker 筆記](https://hackmd.io/@BarryYan/Docker%E7%AD%86%E8%A8%98)