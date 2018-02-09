## Docker on Windows and PHPStorm
https://ollyxar.com/blog/docker-phpstorm-windows

## Start download and run a docker 
docker run -i -t debian /bin/bash

docker is the executable that allows us to interact with Docker the product.
-i is for "interactive", meaning we want to run the container interactively, rather than in the background.
-t is to emulate a terminal. This is necessary when working with the container interactively.
debian is the image name of the container we want to run. We'll see later how to run lots of other containers.
/bin/bash is the command we wanted to run in the container.
The two switches, -i, and -t could have also been combined: -it.


## To run a container in the background
docker run -d image_name /path/to/command

The -d switch -- 'd' for "detached"

## docker ps 

Show the * The IDs of the containers currently running 

## docker exec -it df5ba65e0b92  /bin/bash
Run command in running container ids

## docker kill container_id_1 container_id_2

kill running container id

## Kill and remove docker
docker kill $(docker ps -q)
docker kill `docker ps -q`

Stop all container 

Remove contaner 
docker rm containerid

Remove all container 
docker rm $(docker ps -q)


## Start docker compose
Example:
version: '3'
services:
  web:
    image: php:7-apache
  db:
    image: mysql

docker-compose up

## Run docker compose background
docker-compose up -d

Run with custom file 
docker-compose up -d -f my_compose_file.yml

## List running container sets
docker-compose ps
The docker-compose ps command doesn't list all containers on the system, only those in the current set

## Enter into a running container in the set
docker-compose exec web /bin/bash

## Docker composer kill
docker-compose kill

## Docker composer remove
docker-compose rm

Remove also virtual disk
docker-compose rm -fv

## When changes to the Compose file are applied
docker-compose kill
to stop the containers,
docker-compose up -d
to restart

## Mapping directories

```yml
version: '3'
services:
  web:
    image: php:7-apache
    volumes:
      - ./docroot:/var/www/html
      - ./vendor:/var/www/vendor
  db:
    image: mysql
    volumes:
      - ./db-backups:/var/mysql/backups
```
Specify a sync strategy

```yaml
version: '3'
services:
  web:
    image: php:7-apache
    volumes:
      - ./docroot:/var/www/html:cached
      - ./vendor:/var/www/vendor:delegated
  db:
    image: mysql
    volumes:
      - ./db-backups:/var/mysql/backups
```
## List images

docker images

## Update single images

docker pull imagesName

Example:
docker pull php

## Update docker compose
docker-compose pull

## Best practices when updating images
```bash
docker-compose pull
docker-compose kill
docker-compose up -d
```
In some cases updating an image which already has containers may cause the container to behave unexpectedly. To avoid this, it's best to delete any containers that rely on the images to be updated, first:
```bash
$ docker-compose kill
$ docker-compose rm -vf
$ docker-compose pull
$ docker-compose up -d
```

## Delete images

docker rmi imageNameOrID

## Docker build image
docker build -t imagename .

## Docker login to docker hub
docker login

## Docker tag 
docker tag my_image $DOCKER_ID_USER/my_image

## Docker push 
docker push $DOCKER_ID_USER/my_image

