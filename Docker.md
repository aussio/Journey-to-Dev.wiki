#### Easy Getting Started:
1. Start a new container:
```
$ docker run -d -P -v $HOME/site:/usr/share/nginx/html \
  --name mysite nginx
```
    - From the Nginx image
    - Named "mysite"
    - Replacing the html folder with your local "site" directory, mounting a volume there.
    - "-d" for in Daemon mode, so that it continually runs in the background
2. List your docker-machine's IP:
```
docker-machine ip default
192.168.99.100
```
3. Get the mysite container’s port.
```
$ docker port mysite
80/tcp -> 0.0.0.0:49166
443/tcp -> 0.0.0.0:49165
```

#### Listing containers
```
$ docker ps # Lists only running containers
$ docker ps -a # Lists all containers
```
#### Controlling containers
```
# Start a new container
$ JOB=$(docker run -d ubuntu /bin/sh -c "while true; do echo Hello world; sleep 1; done")

# Stop the container
$ docker stop $JOB

# Start the container
$ docker start $JOB

# Restart the container
$ docker restart $JOB

# SIGKILL a container
$ docker kill $JOB

# Remove a container
$ docker stop $JOB # Container must be stopped to remove it
$ docker rm $JOB
```

#### More Information on Images:
https://docs.docker.com/engine/userguide/dockerimages/

#### More Information on Networks:
https://docs.docker.com/engine/userguide/networkingcontainers/
