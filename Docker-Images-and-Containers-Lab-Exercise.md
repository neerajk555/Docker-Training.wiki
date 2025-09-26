## Lab Overview

This comprehensive lab exercise will guide you through the fundamental operations of working with Docker images and containers. You'll learn how to pull images from Docker Hub, create containers, manage their lifecycle, and perform proper cleanup operations.

## Learning Objectives

By the end of this lab, you will be able to:
- Pull Docker images from Docker Hub
- Create and run containers from pulled images
- Understand container lifecycle management
- Stop and start containers
- Delete containers and images
- Perform proper cleanup of Docker resources

## Prerequisites

- Docker installed on your system (Docker Desktop for Windows/Mac or Docker Engine for Linux)
- Basic understanding of command-line interface
- Administrative privileges on your system

## Lab Environment Setup

Before starting the lab exercises, ensure Docker is running and accessible from your command line.

### Verify Docker Installation

Run the following command to verify Docker is properly installed and running:

```bash
docker --version
```

**Expected Output:**
```
Docker version 24.0.x, build xxxxxxx
```

Check Docker daemon status:

```bash
docker info
```

This should display detailed information about your Docker installation without errors.

---

## Exercise Steps

### Step 1: Pull an Image from Docker Hub

**Objective:** Download a Docker image from the official Docker Hub registry.

#### 1.1 Understanding Docker Pull Command

The `docker pull` command downloads Docker images from a registry (Docker Hub by default). The syntax is:

```bash
docker pull [OPTIONS] NAME[:TAG|@DIGEST]
```

#### 1.2 Pull the Ubuntu Image

We'll start by pulling the official Ubuntu image, which is a lightweight Linux distribution perfect for learning.

```bash
docker pull ubuntu:latest
```

**Command Breakdown:**
- `docker pull`: Command to download images
- `ubuntu`: The image name (repository)
- `latest`: The tag specifying the version (latest is the default tag)

**Expected Output:**
```
latest: Pulling from library/ubuntu
445a6a12be2b: Pull complete
Digest: sha256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Status: Downloaded newer image for ubuntu:latest
docker.io/library/ubuntu:latest
```

#### 1.3 Verify the Image was Downloaded

List all downloaded images to confirm the Ubuntu image is now available locally:

```bash
docker images
```

**Expected Output:**
```
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
ubuntu       latest    3b418d7b466a   2 weeks ago    77.8MB
```

#### 1.4 Pull Additional Images (Optional)

Let's pull another popular image for variety:

```bash
docker pull nginx:alpine
```

**Why Alpine?** Alpine Linux is a security-oriented, lightweight Linux distribution, making it perfect for containers.

**Expected Output:**
```
alpine: Pulling from library/nginx
96526aa774ef: Pull complete
...
Status: Downloaded newer image for nginx:alpine
```

Verify all downloaded images:

```bash
docker images
```

---

### Step 2: Create a New Container from the Pulled Image

**Objective:** Create and run a container using the Ubuntu image we just pulled.

#### 2.1 Understanding Container Creation

Docker containers are created from images. When you run a container, Docker creates a writable layer on top of the image layers.

#### 2.2 Create and Run an Interactive Container

Create an interactive container that allows you to execute commands inside it:

```bash
docker run -it --name my-ubuntu-container ubuntu:latest /bin/bash
```

**Command Breakdown:**
- `docker run`: Create and start a new container
- `-it`: Combined flags for interactive (`-i`) and pseudo-TTY (`-t`)
- `--name my-ubuntu-container`: Assigns a custom name to the container
- `ubuntu:latest`: The image to use
- `/bin/bash`: The command to run inside the container (starts a bash shell)

**Expected Result:**
You should now be inside the container with a prompt similar to:
```
root@containerid:/#
```

#### 2.3 Explore the Container Environment

While inside the container, explore the environment:

```bash
# Check the OS version
cat /etc/os-release

# List files in the root directory
ls -la /

# Check running processes
ps aux

# Check current user
whoami

# Check hostname (this is the container ID)
hostname
```

#### 2.4 Exit the Container

To exit the interactive session:

```bash
exit
```

**Important Note:** When you exit the main process of a container (bash in this case), the container stops running.

#### 2.5 Create a Detached Container

Create a container that runs in the background (detached mode):

```bash
docker run -d --name my-nginx-container nginx:alpine
```

**Command Breakdown:**
- `-d`: Run container in detached mode (in the background)
- `--name my-nginx-container`: Custom name for the container
- `nginx:alpine`: The image to use

**Expected Output:**
```
f1e2d3c4b5a67890abcdef1234567890abcdef1234567890abcdef1234567890
```

This long string is the container ID.

---

### Step 3: Stop the Running Container

**Objective:** Learn how to properly stop running containers.

#### 3.1 List Running Containers

First, let's see what containers are currently running:

```bash
docker ps
```

**Expected Output:**
```
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS     NAMES
f1e2d3c4b5a6   nginx:alpine   "/docker-entrypoint.…"   2 minutes ago   Up 2 minutes   80/tcp    my-nginx-container
```

#### 3.2 List All Containers (Running and Stopped)

To see both running and stopped containers:

```bash
docker ps -a
```

**Expected Output:**
```
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS                     PORTS     NAMES
f1e2d3c4b5a6   nginx:alpine   "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes               80/tcp    my-nginx-container
a1b2c3d4e5f6   ubuntu:latest  "/bin/bash"              5 minutes ago   Exited (0) 2 minutes ago             my-ubuntu-container
```

#### 3.3 Stop the Running Container

Stop the nginx container:

```bash
docker stop my-nginx-container
```

**Alternative method using Container ID:**
```bash
docker stop f1e2d3c4b5a6
```

**Expected Output:**
```
my-nginx-container
```

#### 3.4 Verify Container is Stopped

Check the container status:

```bash
docker ps -a
```

The nginx container should now show "Exited" in the STATUS column.

#### 3.5 Understanding Graceful vs Forced Stop

- `docker stop`: Sends SIGTERM signal, waits 10 seconds, then SIGKILL (graceful)
- `docker kill`: Immediately sends SIGKILL signal (forced)

For demonstration, start the container again and use kill:

```bash
# Start the container
docker start my-nginx-container

# Force stop it
docker kill my-nginx-container
```

---

### Step 4: Delete the Container

**Objective:** Remove containers that are no longer needed to free up system resources.

#### 4.1 Understanding Container Removal

Stopped containers still consume disk space and clutter your system. It's important to remove containers you no longer need.

#### 4.2 Remove a Single Container

Remove the Ubuntu container:

```bash
docker rm my-ubuntu-container
```

**Expected Output:**
```
my-ubuntu-container
```

#### 4.3 Remove a Container by ID

You can also use the container ID (first few characters are sufficient):

```bash
docker rm f1e2d3c4
```

#### 4.4 Force Remove a Running Container

If you need to remove a running container, use the force flag:

```bash
# Start the nginx container first
docker start my-nginx-container

# Force remove it (stops and removes in one command)
docker rm -f my-nginx-container
```

#### 4.5 Remove Multiple Containers

You can remove multiple containers at once:

```bash
# Create some test containers first
docker run --name test1 ubuntu:latest echo "test1"
docker run --name test2 ubuntu:latest echo "test2"

# Remove multiple containers
docker rm test1 test2
```

#### 4.6 Verify Container Removal

Check that containers have been removed:

```bash
docker ps -a
```

The removed containers should no longer appear in the list.

---

### Step 5: Remove the Image

**Objective:** Clean up Docker images to free disk space and maintain a clean environment.

#### 5.1 Understanding Image Removal

Images can be large and consume significant disk space. Removing unused images is important for system maintenance.

#### 5.2 List Current Images

Before removal, see what images are available:

```bash
docker images
```

#### 5.3 Remove the Ubuntu Image

Remove the Ubuntu image:

```bash
docker rmi ubuntu:latest
```

**Expected Output:**
```
Untagged: ubuntu:latest
Untagged: ubuntu@sha256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Deleted: sha256:3b418d7b466xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
Deleted: sha256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

#### 5.4 Remove Images by ID

You can also remove images using their ID:

```bash
# Get the image ID first
docker images

# Remove by ID (first few characters)
docker rmi 3b418d7b
```

#### 5.5 Force Remove Images

If an image is being used by containers (even stopped ones), you might need to force removal:

```bash
docker rmi -f nginx:alpine
```

**Warning:** Force removal can break containers that depend on the image.

#### 5.6 Remove Multiple Images

Remove multiple images at once:

```bash
docker rmi ubuntu:latest nginx:alpine
```

#### 5.7 Remove Unused Images

Docker provides commands to clean up unused images:

```bash
# Remove dangling images (untagged images)
docker image prune

# Remove all unused images
docker image prune -a
```

---

## Cleanup and System Maintenance

### Complete System Cleanup

For comprehensive cleanup of your Docker environment:

#### Remove All Stopped Containers
```bash
docker container prune
```

#### Remove All Unused Images
```bash
docker image prune -a
```

#### Remove All Unused Networks
```bash
docker network prune
```

#### Remove All Unused Volumes
```bash
docker volume prune
```

#### Nuclear Option - Remove Everything
```bash
docker system prune -a --volumes
```

**Warning:** This removes all stopped containers, unused images, networks, and volumes.

### Disk Space Management

Check Docker disk usage:

```bash
docker system df
```

**Expected Output:**
```
TYPE                TOTAL               ACTIVE              SIZE                RECLAIMABLE
Images              2                   1                   77.8MB              77.8MB (100%)
Containers          3                   0                   0B                  0B
Local Volumes       0                   0                   0B                  0B
Build Cache         0                   0                   0B                  0B
```

---

## Troubleshooting Common Issues

### Issue 1: Permission Denied

**Problem:** `permission denied while trying to connect to the Docker daemon`

**Solution:**
- On Linux: Add user to docker group: `sudo usermod -aG docker $USER`
- On Windows/Mac: Ensure Docker Desktop is running

### Issue 2: Image Not Found

**Problem:** `Unable to find image 'imagename:tag'`

**Solution:**
- Check image name spelling
- Verify tag exists on Docker Hub
- Try pulling without specifying tag (defaults to 'latest')

### Issue 3: Container Name Already in Use

**Problem:** `Conflict. The container name "/name" is already in use`

**Solution:**
```bash
# Remove the existing container
docker rm existing-container-name

# Or use a different name
docker run --name new-unique-name ubuntu:latest
```

### Issue 4: Port Already in Use

**Problem:** `Port is already allocated`

**Solution:**
```bash
# Check what's using the port
docker ps

# Stop the container using the port
docker stop container-name

# Or use a different port
docker run -p 8081:80 nginx:alpine
```

---

## Lab Verification Checklist

Complete this checklist to verify you've successfully completed all lab objectives:

- [ ] Successfully pulled an image from Docker Hub
- [ ] Created and ran an interactive container
- [ ] Created and ran a detached container
- [ ] Listed running and stopped containers
- [ ] Stopped a running container
- [ ] Removed containers by name and ID
- [ ] Removed images by name and ID
- [ ] Performed system cleanup operations
- [ ] Verified all resources are properly cleaned up

---

## Additional Learning Resources

### Docker Commands Quick Reference

| Command | Description |
|---------|-------------|
| `docker pull <image>` | Download an image |
| `docker run <image>` | Create and start a container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker stop <container>` | Stop a running container |
| `docker start <container>` | Start a stopped container |
| `docker rm <container>` | Remove a container |
| `docker rmi <image>` | Remove an image |
| `docker images` | List all images |

### Best Practices

1. **Always name your containers** for easier management
2. **Clean up regularly** to avoid disk space issues
3. **Use specific tags** instead of 'latest' in production
4. **Understand the difference** between containers and images
5. **Use `.dockerignore`** files to exclude unnecessary files

### Next Steps

After mastering these basics, consider exploring:
- Docker networking
- Volume management
- Docker Compose for multi-container applications
- Creating custom Docker images with Dockerfile
- Container orchestration with Docker Swarm or Kubernetes

---

## Lab Summary

In this comprehensive lab exercise, you have learned the fundamental operations for working with Docker images and containers:

1. **Image Management**: How to pull images from Docker Hub and manage local image storage
2. **Container Lifecycle**: Creating, running, stopping, and removing containers
3. **Resource Management**: Proper cleanup procedures to maintain system health
4. **Troubleshooting**: Common issues and their solutions

These skills form the foundation for more advanced Docker operations and containerization workflows. Practice these commands regularly to build muscle memory and confidence in working with Docker.

---

**Lab Completion Time:** Approximately 45-60 minutes  
**Difficulty Level:** Beginner  
**Last Updated:** September 2025
