## Problem Statement
You have been asked to tag an image and push it to a local registry or Docker Hub so that the images can be easily identified.

## Learning Objectives
By the end of this lab, you will be able to:
- Tag Docker images using different methods
- Push images to Docker Hub
- Understand Docker image naming conventions
- Work with private registries

## Prerequisites
- Docker installed on your system
- Docker Hub account (for pushing to Docker Hub)
- Basic understanding of Docker commands

---

## Step 1: Prepare a Docker Image

### Explanation
Before we can tag an image, we need to have an image available on our system. We'll use the official nginx image as our example.

### Commands
```bash
# Pull the nginx image from Docker Hub
docker pull nginx:latest

# Verify the image is available
docker images
```

### What happens here?
- `docker pull nginx:latest` downloads the nginx image with the "latest" tag from Docker Hub
- `docker images` lists all images on your local system
- You should see the nginx image in the output with repository "nginx" and tag "latest"

---

## Step 2: Tag an Image Using Image ID

### Explanation
Every Docker image has a unique Image ID (a SHA256 hash). You can tag an image using this ID. This method is useful when you want to create a new tag for an existing image without referencing its current name.

### Commands
```bash
# First, get the Image ID of nginx
docker images nginx

# Tag the image using its Image ID (replace <IMAGE_ID> with actual ID)
docker tag <IMAGE_ID> my-nginx:v1.0

# Verify the new tag was created
docker images
```

### Example Output
```
REPOSITORY   TAG      IMAGE ID       CREATED      SIZE
nginx        latest   87a94228f133   2 days ago   133MB
my-nginx     v1.0     87a94228f133   2 days ago   133MB
```

### What happens here?
- The Image ID is a unique identifier (e.g., 87a94228f133)
- `docker tag <IMAGE_ID> my-nginx:v1.0` creates a new tag pointing to the same image
- Both tags now point to the same underlying image layers
- No additional storage space is used - it's just a new reference

---

## Step 3: Tag an Image Using Image Name

### Explanation
This is the most common way to tag images. You reference an existing image by its repository name and create a new tag.

### Commands
```bash
# Tag the nginx image with a new name
docker tag nginx my-web-server

# Tag with a specific version
docker tag nginx my-web-server:latest

# Verify the tags
docker images | grep -E "(nginx|my-web-server)"
```

### What happens here?
- `docker tag nginx my-web-server` creates a new repository name pointing to the nginx image
- When no tag is specified, Docker automatically uses "latest"
- The original nginx image remains unchanged
- You now have multiple ways to reference the same image

---

## Step 4: Tag an Image Using Image Name and Tag

### Explanation
This method allows you to create more descriptive and version-specific tags. This is essential for managing different versions of your applications.

### Commands
```bash
# Create multiple version tags
docker tag nginx:latest my-app:production
docker tag nginx:latest my-app:v2.1.0
docker tag nginx:latest my-app:stable

# Create environment-specific tags
docker tag nginx:latest my-app:dev
docker tag nginx:latest my-app:staging

# List all tags for verification
docker images | grep my-app
```

### Example Output
```
my-app       production   87a94228f133   2 days ago   133MB
my-app       v2.1.0       87a94228f133   2 days ago   133MB
my-app       stable       87a94228f133   2 days ago   133MB
my-app       dev          87a94228f133   2 days ago   133MB
my-app       staging      87a94228f133   2 days ago   133MB
```

### What happens here?
- Each tag serves a specific purpose (version control, environment designation)
- All tags point to the same image but provide meaningful context
- This naming convention helps in deployment and version management

---

## Step 5: Tag an Image for a Private Repository

### Explanation
When working with private registries (like AWS ECR, Google Container Registry, or your own registry), you need to include the registry URL in the tag.

### Commands
```bash
# Tag for Docker Hub private repository (using your username)
docker tag nginx:latest yourusername/my-private-app:v1.0

# Tag for a private registry server
docker tag nginx:latest localhost:5000/my-private-app:v1.0

# Tag for AWS ECR (example)
docker tag nginx:latest 123456789012.dkr.ecr.us-west-2.amazonaws.com/my-app:latest

# Verify the private repository tags
docker images | grep -E "(yourusername|localhost|amazonaws)"
```

### What happens here?
- The registry URL becomes part of the image name
- `yourusername/my-private-app` indicates a private Docker Hub repository
- `localhost:5000` refers to a local private registry running on port 5000
- The AWS ECR format includes account ID and region information

---

## Step 6: Push Images to Docker Hub

### Explanation
After tagging, you can push your images to Docker Hub or other registries to share them or deploy from different locations.

### Commands
```bash
# Login to Docker Hub (you'll be prompted for credentials)
docker login

# Push the tagged image to Docker Hub
docker push yourusername/my-private-app:v1.0

# Push multiple tags
docker push yourusername/my-private-app:v1.0
docker push yourusername/my-private-app:latest
```

### What happens here?
- `docker login` authenticates you with Docker Hub
- `docker push` uploads the image layers to the registry
- Only new or changed layers are uploaded (efficient bandwidth usage)
- The image becomes available for others to pull

---

## Step 7: Verify and Test Your Tagged Images

### Explanation
It's important to verify that your tagging and pushing operations were successful.

### Commands
```bash
# List all your local images
docker images

# Remove a local image and pull it back from registry
docker rmi yourusername/my-private-app:v1.0
docker pull yourusername/my-private-app:v1.0

# Run a container from your tagged image
docker run -d --name test-container -p 8080:80 yourusername/my-private-app:v1.0

# Check if the container is running
docker ps

# Test the application (if it's a web server)
curl http://localhost:8080

# Clean up
docker stop test-container
docker rm test-container
```

### What happens here?
- Removing and re-pulling confirms the image was successfully pushed
- Running a container tests that the tagged image works correctly
- Port mapping allows you to access the service
- Cleanup commands remove test containers to keep your system clean

---

## Best Practices and Tips

### Naming Conventions
1. **Use semantic versioning**: `my-app:v1.2.3`
2. **Include environment info**: `my-app:v1.0-production`
3. **Use meaningful names**: `web-server:nginx-1.20`
4. **Avoid using 'latest' in production**: Use specific version tags

### Common Commands Summary
```bash
# Basic tagging
docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]

# Push to registry
docker push IMAGE_NAME[:TAG]

# List images
docker images

# Remove tags
docker rmi IMAGE_NAME[:TAG]
```

### Troubleshooting
1. **"Image not found" error**: Check if the source image exists with `docker images`
2. **"Push denied" error**: Ensure you're logged in with `docker login`
3. **"Repository does not exist"**: Create the repository on Docker Hub first
4. **Network issues**: Check your internet connection and firewall settings

---

## Lab Completion Checklist

- [ ] Successfully pulled the nginx image
- [ ] Tagged an image using Image ID
- [ ] Tagged an image using image name
- [ ] Created multiple tags with different versions
- [ ] Tagged an image for private repository
- [ ] Pushed an image to Docker Hub (optional)
- [ ] Verified all operations completed successfully

## Summary

In this lab, you learned how to:
- Tag Docker images using different methods (ID, name, name:tag)
- Prepare images for different registries (public and private)
- Push images to Docker Hub
- Follow Docker image naming best practices
- Troubleshoot common tagging and pushing issues

These skills are essential for managing Docker images in development, testing, and production environments.