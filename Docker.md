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

![Layered Architecture](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/701ab072-9465-47c6-a760-98dc3eadec7a)



## Volume

* The container does not have its own disk like a virtual machine, and once it disappears, the data will disappear with it.
* Volume is a data retention method provided by Docker.
* Map the specified path in the container to the specified path on the host.
* You can use the docker command to create a volume managed by docker or specify the host path by yourself.

![Volume](https://github.com/RoyDeng/spring-boot-helloworld/assets/29953421/2c34ba68-a8f2-4803-af13-c11cacbc83f3)

## Network

### Bridge



### Host



### Overlay



# Operations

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

## DockerFile

### Keywords

* FROM: Set the base image.
* RUN: Execute commands.
* WORKDIR: Set the working directory.
* COPY/ADD: Copy the file into image.
* ENV: Set environment variables.
* EXPOSE: Open ports for other containers.
* CMD/ENTRYPOINT: Executed when the container is started.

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

