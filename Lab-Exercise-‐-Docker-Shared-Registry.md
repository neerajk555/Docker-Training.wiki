## Problem Statement
Your colleague requests you to share a Docker image that you have created. You must push the Docker image to a shared registry so that he can use it.

## Objective
In this lab, you will learn how to:
- Set up a local shared registry for team collaboration
- Pull an image from Docker Hub to use as an example
- Tag the image appropriately for your local registry
- Push the image to the local registry for sharing
- Stop the registry once your work is complete

## Prerequisites
- Docker installed and running on your system
- Basic understanding of Docker commands
- Network access to pull images from Docker Hub
- Understanding of Docker registry concepts

---

## Step-by-Step Instructions

### Step 1: Set Up a Shared Local Registry

**Objective:** Deploy a local Docker registry that can be used by team members to share images.

**Command:**
```bash
docker run -d -p 5000:5000 --restart=always --name shared-registry registry:2
```

**Detailed Explanation:**
- `docker run`: Creates and starts a new container
- `-d`: Runs the container in detached mode (background)
- `-p 5000:5000`: Maps port 5000 on host to port 5000 in container
  - Port 5000 is the standard port for Docker registries
  - This makes the registry accessible at `localhost:5000`
- `--restart=always`: Automatically restarts the container if it stops
  - Useful for shared registries that need to stay available
  - Survives Docker daemon restarts and system reboots
- `--name shared-registry`: Assigns a descriptive name for easy management
- `registry:2`: Uses the official Docker registry image version 2

**Expected Output:**
```
Unable to find image 'registry:2' locally
2: Pulling from library/registry
4f4fb700ef54: Pull complete
2b2f6bfb7f8b: Pull complete
...
Status: Downloaded newer image for registry:2
[container_id]
```

**Verification:**
```bash
# Check if registry is running
docker ps

# Test registry endpoint
curl http://localhost:5000/v2/
```

**Expected Registry Response:**
```json
{}
```

This empty JSON response confirms the registry is running and accessible.

**Understanding Shared Registry Benefits:**
- **Team Collaboration**: Multiple developers can share custom images
- **Local Network Speed**: Faster than pulling from external registries
- **Private Images**: Keep proprietary images within your organization
- **Offline Development**: Works without internet once images are cached

---

### Step 2: Pull an Image from Docker Hub

**Objective:** Download a useful image from Docker Hub that we can share with colleagues through our local registry.

**Command:**
```bash
docker pull nginx:alpine
```

**Detailed Explanation:**
- `docker pull`: Downloads an image from a registry (Docker Hub by default)
- `nginx:alpine`: Specifies the image and tag
  - `nginx`: Popular web server, useful for many projects
  - `alpine`: Lightweight Linux distribution (~5MB vs ~130MB for standard)
  - This image is commonly needed by team members for web development

**Why Choose nginx:alpine:**
- **Lightweight**: Small size means faster transfers
- **Popular**: Commonly used base image for web applications
- **Stable**: Well-maintained official image
- **Versatile**: Useful for static sites, reverse proxy, load balancing

**Expected Output:**
```
alpine: Pulling from library/nginx
4f4fb700ef54: Pull complete
c9a86936e4e5: Pull complete
...
Digest: sha256:abc123def456...
Status: Downloaded newer image for nginx:alpine
```

**Verification:**
```bash
# Check if image was downloaded
docker images nginx

# Quick test of the image
docker run -d -p 8080:80 --name test-nginx nginx:alpine
```

Visit `http://localhost:8080` to see nginx welcome page, then clean up:
```bash
docker stop test-nginx
docker rm test-nginx
```

**Alternative Images You Could Use:**
```bash
# For Node.js development teams
docker pull node:alpine

# For Python development teams
docker pull python:3.9-alpine

# For database teams
docker pull postgres:alpine
```

---

### Step 3: Tag the Image You Want to Push

**Objective:** Create an appropriate tag that points to your local registry, following naming conventions for shared registries.

**Command:**
```bash
docker tag nginx:alpine localhost:5000/nginx:alpine
```

**Detailed Explanation:**
- `docker tag`: Creates a new tag reference to an existing image
- `nginx:alpine`: Source image (the one we pulled from Docker Hub)
- `localhost:5000/nginx:alpine`: New tag for local registry
  - `localhost:5000`: Registry location (our shared registry)
  - `nginx`: Repository name (keeping it simple and recognizable)
  - `alpine`: Tag to specify the variant

**Understanding Registry Tagging:**
The format for registry tags is: `[registry-host]:[port]/[repository]:[tag]`
- **registry-host**: Where the registry runs (localhost in our case)
- **port**: Registry port (5000 is standard)
- **repository**: Image name (should be descriptive)
- **tag**: Version or variant identifier

**Creating Multiple Tags for Team Use:**
```bash
# Create additional useful tags
docker tag nginx:alpine localhost:5000/nginx:latest
docker tag nginx:alpine localhost:5000/webserver:alpine
docker tag nginx:alpine localhost:5000/nginx:v1.21
```

**Verification:**
```bash
docker images | findstr localhost:5000
```

**Expected Output:**
```
localhost:5000/nginx          alpine    abc123def456   2 days ago   23.4MB
localhost:5000/nginx          latest    abc123def456   2 days ago   23.4MB
localhost:5000/webserver      alpine    abc123def456   2 days ago   23.4MB
```

Notice all tags share the same image ID, confirming they reference the same image.

**Best Practices for Team Tagging:**
- **Use Descriptive Names**: `webserver`, `database`, `api-gateway`
- **Include Version Information**: `v1.0`, `stable`, `dev`
- **Follow Team Conventions**: Establish consistent naming patterns
- **Document Available Images**: Maintain a list for team reference

---

### Step 4: Push the Image to the Local Registry

**Objective:** Upload the tagged image to your shared registry so colleagues can access it.

**Command:**
```bash
docker push localhost:5000/nginx:alpine
```

**Detailed Explanation:**
- `docker push`: Uploads image layers to the specified registry
- `localhost:5000/nginx:alpine`: The tagged image to upload
- The push process uploads only new layers (deduplication saves bandwidth)

**Expected Output:**
```
The push refers to repository [localhost:5000/nginx]
4f4fb700ef54: Pushed
c9a86936e4e5: Pushed
8b15606a9e3e: Pushed
alpine: digest: sha256:abc123def456... size: 1234
```

**Understanding the Push Process:**
1. **Layer Analysis**: Docker identifies which layers need uploading
2. **Compression**: Layers are compressed for efficient transfer
3. **Upload**: Only new/changed layers are uploaded
4. **Verification**: Registry confirms successful storage
5. **Manifest Creation**: Registry creates manifest linking layers

**Push All Tags (Optional):**
```bash
# Push all tags for nginx repository
docker push localhost:5000/nginx --all-tags

# Or push individual tags
docker push localhost:5000/nginx:latest
docker push localhost:5000/webserver:alpine
```

**Verification:**
```bash
# Check what's in the registry
curl http://localhost:5000/v2/_catalog

# Check tags for nginx repository
curl http://localhost:5000/v2/nginx/tags/list
```

**Expected Registry Catalog:**
```json
{"repositories":["nginx","webserver"]}
```

**Expected Tags List:**
```json
{"name":"nginx","tags":["alpine","latest","v1.21"]}
```

---

### Step 5: Test Colleague Access to Shared Image

**Objective:** Simulate how your colleague would access and use the shared image from your local registry.

**Step 5a: Simulate Colleague Environment**

Remove local copies to simulate a colleague's clean environment:
```bash
# Remove original Docker Hub image
docker rmi nginx:alpine

# Remove local registry tags
docker rmi localhost:5000/nginx:alpine
docker rmi localhost:5000/nginx:latest
```

**Step 5b: Pull from Shared Registry (Colleague Perspective)**

**Command:**
```bash
docker pull localhost:5000/nginx:alpine
```

**Expected Output:**
```
alpine: Pulling from localhost:5000/nginx
4f4fb700ef54: Pull complete
c9a86936e4e5: Pull complete
...
Digest: sha256:abc123def456...
Status: Downloaded newer image for localhost:5000/nginx:alpine
```

**Step 5c: Use the Shared Image**

**Test the shared image works correctly:**
```bash
# Run container from shared registry image
docker run -d -p 8080:80 --name colleague-test localhost:5000/nginx:alpine

# Check if it's working
curl http://localhost:8080
```

**Step 5d: Colleague Workflow Documentation**

Create instructions for your colleague:

**Instructions for Colleague:**
```markdown
## Using Shared Images from Team Registry

### Pull the shared nginx image:
docker pull localhost:5000/nginx:alpine

### Run a web server:
docker run -d -p 8080:80 --name my-webserver localhost:5000/nginx:alpine

### Copy your files to the server:
docker cp ./my-website/. my-webserver:/usr/share/nginx/html/

### Access your site:
Open http://localhost:8080 in browser
```

**Cleanup test:**
```bash
docker stop colleague-test
docker rm colleague-test
```

---

### Step 6: Stop the Registry Once Work is Complete

**Objective:** Properly shut down the shared registry when it's no longer needed, while preserving data for future use.

**Step 6a: Check Registry Usage**

Before stopping, verify what's stored:
```bash
# Check running containers using registry images
docker ps --filter ancestor=localhost:5000/nginx:alpine

# Check registry contents
curl http://localhost:5000/v2/_catalog
```

**Step 6b: Stop the Registry Container**

**Command:**
```bash
docker stop shared-registry
```

**Detailed Explanation:**
- `docker stop`: Gracefully stops the container
- `shared-registry`: Name of our registry container
- This preserves all stored images and data
- The registry can be restarted later with all images intact

**Expected Output:**
```
shared-registry
```

**Step 6c: Verify Registry is Stopped**

```bash
# Check container status
docker ps -a | findstr shared-registry

# Verify registry endpoint is no longer accessible
curl http://localhost:5000/v2/
```

The curl command should fail, confirming the registry is stopped.

**Step 6d: Optional - Restart Registry Later**

If you need the registry again:
```bash
# Restart the existing container (preserves all data)
docker start shared-registry

# Or create a new registry container
docker run -d -p 5000:5000 --restart=always --name new-shared-registry registry:2
```

**Step 6e: Complete Cleanup (Optional)**

If you want to completely remove the registry and free up space:
```bash
# Remove the registry container
docker rm shared-registry

# Remove registry image
docker rmi registry:2

# Remove shared images (if no longer needed)
docker rmi localhost:5000/nginx:alpine
```

**Data Persistence Considerations:**
- **Default Setup**: Registry data is lost when container is removed
- **Persistent Storage**: Use volumes for permanent data storage:
  ```bash
  docker run -d -p 5000:5000 -v registry-data:/var/lib/registry --name persistent-registry registry:2
  ```

---

## Understanding Team Collaboration Workflow

**Complete Team Workflow Summary:**

1. **Developer A** (You):
   - Sets up shared registry
   - Pulls image from Docker Hub
   - Tags for local registry
   - Pushes to shared registry
   - Shares registry location with team

2. **Developer B** (Colleague):
   - Connects to shared registry
   - Pulls shared image
   - Uses image for development
   - Can also push modified versions back

3. **Team Benefits**:
   - Faster image distribution within local network
   - Consistent base images across team
   - Reduced external bandwidth usage
   - Private image sharing capability

## Key Concepts Learned

1. **Shared Registry Setup**: How to deploy a local registry for team collaboration using standard ports and restart policies.

2. **Image Lifecycle Management**: The complete process of pull → tag → push → share for team image distribution.

3. **Registry Naming Conventions**: Proper tagging strategies for shared registries that make images discoverable and usable by team members.

4. **Team Collaboration Workflow**: Understanding how multiple developers can share and access images through a common registry.

5. **Registry Lifecycle Management**: Starting, stopping, and maintaining shared registries while preserving data and ensuring availability.

6. **Network-Based Image Sharing**: How local registries improve team efficiency by reducing external dependencies and increasing transfer speeds.

## Troubleshooting Tips

**If registry won't start:**
- Check if port 5000 is already in use: `netstat -an | findstr 5000`
- Try a different port: `docker run -d -p 5001:5000 --name shared-registry registry:2`
- Check Docker daemon is running: `docker version`

**If push fails:**
- Verify registry is running: `docker ps`
- Check image tag format: `localhost:5000/image:tag`
- Test registry connectivity: `curl http://localhost:5000/v2/`
- Ensure image exists locally: `docker images`

**If colleague can't access:**
- Verify registry is running: `docker ps`
- Check firewall settings (may block port 5000)
- Test from colleague's machine: `curl http://your-ip:5000/v2/`
- Consider network configuration in corporate environments

**If registry data is lost:**
- Use persistent volumes for production registries
- Implement backup strategies for important images
- Document image rebuild procedures

## Advanced Team Scenarios

**Multi-Registry Setup:**
```bash
# Development registry
docker run -d -p 5000:5000 --name dev-registry registry:2

# Staging registry
docker run -d -p 5001:5000 --name staging-registry registry:2

# Production registry (with persistence)
docker run -d -p 5002:5000 -v prod-registry:/var/lib/registry --name prod-registry registry:2
```

**Cross-Team Image Sharing:**
```bash
# Tag for multiple teams
docker tag myapp:latest localhost:5000/frontend/myapp:v1.0
docker tag myapp:latest localhost:5000/backend/myapp:v1.0
docker tag myapp:latest localhost:5000/devops/myapp:latest
```

**Automated Team Workflows:**
```bash
# Script for daily image updates
#!/bin/bash
docker pull nginx:alpine
docker tag nginx:alpine localhost:5000/nginx:$(date +%Y%m%d)
docker push localhost:5000/nginx:$(date +%Y%m%d)
```

---

## Summary

This lab demonstrated a complete team collaboration workflow using a shared Docker registry:

1. **Set up a shared local registry** with appropriate restart policies for team availability
2. **Pulled a useful image** from Docker Hub that team members commonly need
3. **Tagged the image** following registry naming conventions for easy team access  
4. **Pushed to the shared registry** making it available for colleague use
5. **Tested colleague access** to ensure the sharing workflow functions correctly
6. **Properly stopped the registry** while preserving data and understanding lifecycle management

You now understand how to facilitate Docker image sharing within development teams, reducing external dependencies and improving collaboration efficiency. This workflow is essential for teams working with custom images, modified base images, or in environments with limited external internet access.