Welcome to the docker-node-redis wiki!

# **Build** a docker image from Dockerfile with Tagging(`<docker id`>/`<name`>)
**_docker build -t `<docker id`>/`<name`> ._**  => don't miss the . at the end 

without tag this would be => **_docker build ._**

**Run** the created image in a container with port mapping

_**docker run -p `<localport`>:`<container port`> `<docker id`>/`<name`>**_(Image ID or tag)

to bash into the container 

_**docker exec -it <container id> sh**_ => to get the container id, get it using **_docker ps_** or _**docker container ls**_