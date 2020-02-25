Welcome to the docker-node-redis wiki!

# Build a docker image from Dockerfile with Tagging(`<docker id`>/`<name`>)
docker build -t `<docker id`>/`<name`> .  => don't miss the . at the end 

Run the created image in a container with port mapping

docker run -p `<localport`>:`<container port`> `<docker id`>/`<name`>(Image ID or tag)