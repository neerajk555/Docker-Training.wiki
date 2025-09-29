## Basic Commands
- **docker run**: Create and start a container.
  - Example: `docker run -d -p 80:80 nginx`
  
- **docker ps**: List running containers.
  
- **docker ps -a**: List all containers (running and stopped).

- **docker stop [CONTAINER_ID]**: Stop a running container.

- **docker start [CONTAINER_ID]**: Start a stopped container.

- **docker rm [CONTAINER_ID]**: Remove a stopped container.

- **docker rmi [IMAGE_ID]**: Remove an image.

## Image Management
- **docker images**: List all images on the local machine.

- **docker pull [IMAGE_NAME]**: Download an image from a registry.
  - Example: `docker pull ubuntu`

- **docker push [IMAGE_NAME]**: Upload an image to a registry.

- **docker tag [SOURCE_IMAGE] [TARGET_IMAGE]**: Tag an image for easier reference.
  - Example: `docker tag ubuntu my-ubuntu:latest`

## Dockerfile Instructions
- **FROM**: Specify the base image.
  - Example: `FROM ubuntu:latest`

- **RUN**: Execute commands in a new layer on top of the current image.
  - Example: `RUN apt-get update && apt-get install -y nginx`

- **COPY**: Copy files from the host to the image.
  - Example: `COPY . /app`

- **CMD**: Specify the default command to run when the container starts.
  - Example: `CMD ["nginx", "-g", "daemon off;"]`

- **ENTRYPOINT**: Configure a container that will run as an executable.
  - Example: `ENTRYPOINT ["python", "app.py"]`

## Networking
- **docker network ls**: List all networks.

- **docker network create [NETWORK_NAME]**: Create a new network.

- **docker network connect [NETWORK_NAME] [CONTAINER_ID]**: Connect a container to a network.

## Volume Management
- **docker volume ls**: List all volumes.

- **docker volume create [VOLUME_NAME]**: Create a new volume.

- **docker run -v [VOLUME_NAME]:[CONTAINER_PATH]**: Mount a volume to a container.
  - Example: `docker run -v mydata:/data ubuntu`

## Troubleshooting
- **docker logs [CONTAINER_ID]**: View logs from a container.

- **docker exec -it [CONTAINER_ID] /bin/bash**: Access a running container's shell.

- **docker inspect [CONTAINER_ID]**: Get detailed information about a container.

## Docker Compose
- **docker-compose up**: Start services defined in a `docker-compose.yml` file.

- **docker-compose down**: Stop and remove containers defined in a `docker-compose.yml` file.

## Useful Tips
- Use `-d` flag with `docker run` to run containers in detached mode.
- Use `--rm` flag to automatically remove containers after they exit.
- Use `-it` flag to run containers interactively with a terminal.

This cheatsheet summarizes essential Docker commands and concepts to help you quickly reference and utilize Docker effectively.