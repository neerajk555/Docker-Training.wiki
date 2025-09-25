## Prerequisites
- Ubuntu system with Docker installed
- User has sudo privileges or is in the docker group
- Internet connection for pulling images from Docker Hub

## Learning Objectives
By the end of this lab, you will be able to:
- Search for Docker images on Docker Hub
- Pull Docker images from a registry
- Create and run containers from pulled images
- Inspect running containers
- Stop and remove containers

## Lab Duration
Estimated time: 30 minutes

---

## Step 1: Verify Docker Installation

First, let's verify that Docker is properly installed and running on your Ubuntu system.

```bash
# Check Docker version
docker --version

# Check Docker service status
sudo systemctl status docker

# Test Docker installation
docker run hello-world
```

**Expected Output:**
- Docker version information should be displayed
- Docker service should be active (running)
- Hello-world container should run successfully and display a welcome message

---

## Step 2: Search for Available Images

Before pulling an image, let's search for available images on Docker Hub.

```bash
# Search for nginx images
docker search nginx

# Search for ubuntu images
docker search ubuntu

# Search for python images (limit results to 5)
docker search --limit 5 python
```

**Expected Output:**
- A list of available images with their descriptions, stars, and official status
- Notice the "OFFICIAL" column indicating officially maintained images

---

## Step 3: Pull Docker Images

Now let's pull some popular images from Docker Hub.

### 3.1 Pull the Official Nginx Image

```bash
# Pull the latest nginx image
docker pull nginx

# Pull a specific version of nginx
docker pull nginx:1.21-alpine
```

### 3.2 Pull the Official Ubuntu Image

```bash
# Pull the latest ubuntu image
docker pull ubuntu

# Pull a specific Ubuntu version
docker pull ubuntu:20.04
```

### 3.3 Pull the Official Python Image

```bash
# Pull the latest python image
docker pull python:3.9-slim
```

**Expected Output:**
- Docker will download the image layers
- You'll see progress bars showing the download status
- A message confirming successful pull

---

## Step 4: List Downloaded Images

Check which images are now available locally on your system.

```bash
# List all local images
docker images

# List images with specific formatting
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}"

# Show image IDs only
docker images -q
```

**Expected Output:**
- A table showing REPOSITORY, TAG, IMAGE ID, CREATED, and SIZE
- All the images you just pulled should be listed

---

## Step 5: Create and Run Containers

Now let's create containers from the pulled images.

### 5.1 Run an Nginx Container

```bash
# Run nginx container in detached mode with port mapping
docker run -d --name my-nginx -p 8080:80 nginx

# Check if the container is running
docker ps
```

### 5.2 Run an Interactive Ubuntu Container

```bash
# Run ubuntu container interactively
docker run -it --name my-ubuntu ubuntu:20.04 /bin/bash

# Inside the container, run some commands:
# cat /etc/os-release
# ls /
# exit (to exit the container)
```

### 5.3 Run a Python Container with Volume Mount

```bash
# Create a directory for our Python scripts
mkdir -p ~/docker-lab/python-scripts

# Create a simple Python script
echo 'print("Hello from Docker Python container!")' > ~/docker-lab/python-scripts/hello.py

# Run Python container with volume mount
docker run -it --name my-python -v ~/docker-lab/python-scripts:/app python:3.9-slim python /app/hello.py
```

---

## Step 6: Inspect Running Containers

Let's examine our running containers in detail.

```bash
# List all running containers
docker ps

# List all containers (including stopped ones)
docker ps -a

# Get detailed information about a specific container
docker inspect my-nginx

# Check container logs
docker logs my-nginx

# Check container resource usage
docker stats my-nginx --no-stream
```

---

## Step 7: Test the Nginx Container

Since we mapped port 8080 to the nginx container, let's test it.

```bash
# Test nginx using curl (install if needed)
curl http://localhost:8080

# Or check the nginx welcome page in a browser
# Navigate to: http://localhost:8080
```

**Expected Output:**
- You should see the default nginx welcome page HTML content

---

## Step 8: Execute Commands in Running Containers

You can execute commands inside running containers.

```bash
# Execute a command in the running nginx container
docker exec my-nginx ls -la /usr/share/nginx/html

# Open an interactive shell in the nginx container
docker exec -it my-nginx /bin/bash

# Inside the container, you can:
# - Navigate the file system
# - Check processes: ps aux
# - Exit when done: exit
```

---

## Step 9: Stop and Start Containers

Learn how to control container lifecycle.

```bash
# Stop a running container
docker stop my-nginx

# Start a stopped container
docker start my-nginx

# Restart a container
docker restart my-nginx

# Check container status
docker ps -a
```

---

## Step 10: Clean Up Resources

Finally, let's clean up the containers and images we created.

### 10.1 Remove Containers

```bash
# Stop all running containers
docker stop $(docker ps -q)

# Remove specific containers
docker rm my-nginx my-ubuntu my-python

# Remove all stopped containers
docker container prune
```

### 10.2 Remove Images (Optional)

```bash
# Remove specific images
docker rmi nginx ubuntu:20.04 python:3.9-slim

# Remove all unused images
docker image prune -a
```

---

## Verification and Troubleshooting

### Common Commands for Verification:

```bash
# Check Docker system information
docker system info

# Check disk usage by Docker
docker system df

# View Docker events in real-time
docker events

# Get help for any Docker command
docker --help
docker run --help
```

### Common Issues and Solutions:

1. **Permission Denied Error:**
   ```bash
   # Add user to docker group (requires logout/login)
   sudo usermod -aG docker $USER
   ```

2. **Port Already in Use:**
   ```bash
   # Use a different port
   docker run -d --name my-nginx -p 8081:80 nginx
   ```

3. **Container Name Already Exists:**
   ```bash
   # Use a different name or remove the existing container
   docker rm container-name
   ```

---

## Summary

In this lab exercise, you have successfully:

✅ Verified Docker installation  
✅ Searched for images on Docker Hub  
✅ Pulled multiple Docker images  
✅ Created and ran containers from images  
✅ Inspected running containers  
✅ Executed commands inside containers  
✅ Managed container lifecycle (stop/start)  
✅ Cleaned up resources  

## Next Steps

- Explore Docker Compose for multi-container applications
- Learn about creating custom Docker images using Dockerfile
- Practice with Docker networking and volumes
- Study container orchestration with Docker Swarm or Kubernetes

---

## Additional Resources

- [Docker Official Documentation](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)