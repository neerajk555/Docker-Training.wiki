## Problem Statement
You have been asked by your team lead to deploy a registry to store images so that the images can be removed from the local cache.

## Objective
In this lab, you will learn how to:
- Deploy a local Docker registry
- Pull images from Docker Hub and push them to your local registry
- Manage local image cache by removing images
- Pull images from your local registry

## Prerequisites
- Docker installed and running on your system
- Basic understanding of Docker commands
- Internet connection to pull images from Docker Hub

---

## Step-by-Step Instructions

### Step 1: Run a Local Registry

**Objective:** Deploy a local Docker registry container that will serve as your private image repository.

**Command:**
```bash
docker run -d -p 5000:5000 --name registry registry:2
```

**Detailed Explanation:**
- `docker run`: Creates and starts a new container
- `-d`: Runs the container in detached mode (in the background)
- `-p 5000:5000`: Maps port 5000 on your host machine to port 5000 in the container
  - First 5000: Host machine port
  - Second 5000: Container port
- `--name registry`: Assigns the name "registry" to the container for easy reference
- `registry:2`: Uses the official Docker registry image version 2

**Expected Output:**
```
Unable to find image 'registry:2' locally
2: Pulling from library/registry
...
Status: Downloaded newer image for registry:2
[container_id]
```

**Verification:**
Check if the registry is running:
```bash
docker ps
```
You should see the registry container listed and running on port 5000.

---

### Step 2: Pull an Image from Docker Hub and Tag It

**Objective:** Download an image from Docker Hub and prepare it for pushing to your local registry by adding appropriate tags.

**Commands:**
```bash
# Pull Ubuntu image from Docker Hub
docker pull ubuntu:20.04

# Tag the image for your local registry
docker tag ubuntu:20.04 localhost:5000/ubuntu:20.04
```

**Detailed Explanation:**

**First Command (`docker pull ubuntu:20.04`):**
- Downloads the `ubuntu:20.04` image from Docker Hub
- This is a popular base image (~72MB) commonly used in production
- Docker automatically pulls from `docker.io/library/ubuntu`
- The `20.04` tag specifies Ubuntu 20.04 LTS version

**Second Command (`docker tag ubuntu:20.04 localhost:5000/ubuntu:20.04`):**
- Creates a new tag for the existing image
- `ubuntu:20.04`: Source image name with specific version tag
- `localhost:5000/ubuntu:20.04`: New tag pointing to your local registry
  - `localhost:5000`: Registry location (your local registry)
  - `ubuntu:20.04`: Image name and tag in the local registry
- This doesn't create a new image, just adds a new reference

**Verification:**
```bash
docker images
```
You should see both tags listed:
```
REPOSITORY                   TAG       IMAGE ID       CREATED        SIZE
ubuntu                       20.04     [image_id]     2 weeks ago    72.8MB
localhost:5000/ubuntu        20.04     [image_id]     2 weeks ago    72.8MB
```

---

### Step 3: Push the Image to Local Registry and Remove from Local Cache

**Objective:** Upload the tagged image to your local registry and then clean up local storage.

**Commands:**
```bash
# Push the image to your local registry
docker push localhost:5000/ubuntu:20.04

# Remove the image from local cache
docker rmi ubuntu:20.04 localhost:5000/ubuntu:20.04
```

**Detailed Explanation:**

**First Command (`docker push localhost:5000/ubuntu:20.04`):**
- Uploads the tagged image to your local registry
- The registry stores the image layers and metadata
- Uses HTTP API to communicate with the registry on port 5000
- May take a few moments due to Ubuntu's larger size compared to minimal images

**Expected Push Output:**
```
The push refers to repository [localhost:5000/ubuntu]
[layer_id]: Pushed
[layer_id]: Pushed
[layer_id]: Pushed
20.04: digest: sha256:[digest_hash] size: [size]
```

**Second Command (`docker rmi ubuntu:20.04 localhost:5000/ubuntu:20.04`):**
- `docker rmi`: Removes images from local Docker storage
- Removes both tags we created
- This frees up ~72MB of local disk space
- The image still exists in your local registry

**Expected Removal Output:**
```
Untagged: ubuntu:20.04
Untagged: ubuntu@sha256:[digest]
Untagged: localhost:5000/ubuntu:20.04
Untagged: localhost:5000/ubuntu@sha256:[digest]
Deleted: sha256:[image_id]
Deleted: sha256:[layer_id]
Deleted: sha256:[layer_id]
```

**Verification:**
```bash
# Check local images (should not show ubuntu:20.04)
docker images

# Verify image exists in registry
curl http://localhost:5000/v2/_catalog
```

---

### Step 4: Pull the Image from Local Registry and Stop the Registry

**Objective:** Retrieve the image from your local registry and clean up the registry container.

**Commands:**
```bash
# Pull the image from your local registry
docker pull localhost:5000/ubuntu:20.04

# Test the pulled image
docker run -it --rm localhost:5000/ubuntu:20.04 /bin/bash

# Stop and remove the registry container
docker stop registry
docker rm registry
```

**Detailed Explanation:**

**First Command (`docker pull localhost:5000/ubuntu:20.04`):**
- Downloads the image from your local registry instead of Docker Hub
- Demonstrates that your local registry is working properly
- Uses the same `docker pull` command but with local registry URL

**Second Command (`docker run -it --rm localhost:5000/ubuntu:20.04 /bin/bash`):**
- `-it`: Interactive mode with pseudo-TTY (allows you to interact with the container)
- `--rm`: Automatically removes the container when it exits
- `/bin/bash`: Starts a bash shell inside the Ubuntu container
- This opens an interactive Ubuntu shell to verify the image works correctly
- Type `exit` to leave the container

**Third and Fourth Commands (Stop and Remove Registry):**
- `docker stop registry`: Gracefully stops the registry container
- `docker rm registry`: Removes the stopped container
- Cleans up resources when the registry is no longer needed

**Expected Output from Ubuntu container:**
```
root@[container_id]:/#
```
You now have an interactive Ubuntu shell. You can run commands like:
- `cat /etc/os-release` - to see Ubuntu version information
- `ls /` - to explore the filesystem
- `exit` - to leave the container

**Final Verification:**
```bash
# Check that registry container is gone
docker ps -a

# Confirm image is still available locally
docker images
```

---

## Key Concepts Learned

1. **Local Registry Deployment**: How to run a private Docker registry for storing images locally or within an organization.

2. **Image Tagging**: Understanding how to tag images appropriately for different registries using the format `registry-url/image-name:tag`.

3. **Registry Communication**: How Docker communicates with registries using HTTP/HTTPS protocols on specific ports.

4. **Cache Management**: Strategies for managing local storage by removing images while keeping them available in registries.

5. **Registry Workflow**: The complete cycle of pull → tag → push → remove → pull that's common in enterprise Docker workflows.

## Troubleshooting Tips

**If the registry doesn't start:**
- Check if port 5000 is already in use: `netstat -an | findstr 5000`
- Try a different port: `docker run -d -p 5001:5000 --name registry registry:2`

**If push fails:**
- Ensure the registry is running: `docker ps`
- Check the tag format: `localhost:5000/image-name`
- Verify network connectivity: `curl http://localhost:5000/v2/`

**If pull from local registry fails:**
- Confirm image exists: `curl http://localhost:5000/v2/_catalog`
- Check registry logs: `docker logs registry`

## Cleanup Commands

To completely clean up after this lab:
```bash
# Remove any remaining ubuntu images
docker rmi localhost:5000/ubuntu:20.04 ubuntu:20.04

# Remove registry container if still running
docker stop registry && docker rm registry

# Remove registry image
docker rmi registry:2
```

---

## Summary

This lab demonstrated how to deploy a local Docker registry for image storage and management. You learned the complete workflow of setting up a registry, pushing images to it, managing local cache storage, and retrieving images when needed. This pattern is essential for enterprise Docker deployments where organizations need private image repositories for security and performance reasons.