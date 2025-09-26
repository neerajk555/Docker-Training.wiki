
## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Lab Objectives](#lab-objectives)
3. [Lab Setup and Environment Preparation](#lab-setup-and-environment-preparation)
4. [Module 1: Docker Image Tagging](#module-1-docker-image-tagging)
5. [Module 2: Docker Registry Deployment](#module-2-docker-registry-deployment)
6. [Module 3: Registry Configuration](#module-3-registry-configuration)
7. [Module 4: Registry Authentication](#module-4-registry-authentication)
8. [Module 5: Docker Hub Operations](#module-5-docker-hub-operations)
9. [Module 6: Local Registry Operations](#module-6-local-registry-operations)
10. [Module 7: Image Inspection and Management](#module-7-image-inspection-and-management)
11. [Module 8: Advanced Image Operations](#module-8-advanced-image-operations)
12. [Lab Cleanup](#lab-cleanup)
13. [Troubleshooting Guide](#troubleshooting-guide)

## Prerequisites

### System Requirements
- Linux environment (Ubuntu 18.04+ recommended)
- Docker CE installed and running
- Sudo privileges
- Internet connection for pulling images
- At least 2GB available disk space

### Knowledge Requirements
- Basic understanding of Docker concepts
- Familiarity with Linux command line
- Understanding of containerization concepts

### Verification of Prerequisites
Before starting the lab, verify your environment:

```bash
# Check Docker installation and version
sudo docker --version
# Expected output: Docker version 20.x.x or higher

# Check Docker service status
sudo systemctl status docker
# Expected: Active (running)

# Test Docker functionality
sudo docker run hello-world
# Expected: Successful execution with "Hello from Docker!" message

# Check available disk space
df -h
# Ensure at least 2GB free space
```

## Lab Objectives

By the end of this lab, you will be able to:

1. **Image Tagging Mastery**: Tag Docker images using different methods (ID, name, repository)
2. **Registry Deployment**: Deploy and manage local Docker registries
3. **Registry Configuration**: Configure registry settings and customize behavior
4. **Authentication Setup**: Implement registry authentication mechanisms
5. **Docker Hub Integration**: Push and pull images from Docker Hub
6. **Local Registry Operations**: Manage images in local registries
7. **Image Management**: Inspect, remove, and maintain Docker images
8. **Best Practices**: Apply Docker image management best practices

## Lab Setup and Environment Preparation

### Step 1: Create Lab Working Directory

```bash
# Create a dedicated directory for this lab
mkdir -p ~/docker-lab/registry-config
cd ~/docker-lab

# Create subdirectories for organization
mkdir -p images registry-data auth config apps

# Verify directory structure
ls -la
```

**Expected Output:**
```
total 24
drwxr-xr-x 6 user user 4096 [date] .
drwxr-xr-x 3 user user 4096 [date] ..
drwxr-xr-x 2 user user 4096 [date] apps
drwxr-xr-x 2 user user 4096 [date] auth
drwxr-xr-x 2 user user 4096 [date] config
drwxr-xr-x 2 user user 4096 [date] images
drwxr-xr-x 2 user user 4096 [date] registry-data
```

### Step 2: Environment Preparation

```bash
# Clean any existing Docker containers and images (optional)
sudo docker container prune -f
sudo docker image prune -f

# Set environment variables for the lab
export LAB_REGISTRY_PORT=5000
export LAB_REGISTRY_NAME=lab-registry

echo "Lab environment prepared successfully"
```

## Module 1: Docker Image Tagging

### Learning Objectives
- Understand different methods of image tagging
- Practice tagging with image IDs, names, and repositories
- Create multiple tags for the same image

### Step 1.1: Pull Base Image for Tagging Exercises

```bash
# Pull the latest nginx image
sudo docker pull nginx:latest
```

**Expected Output:**
```
latest: Pulling from library/nginx
a2abf6c4d29d: Pull complete
...
Status: Downloaded newer image for nginx:latest
docker.io/library/nginx:latest
```

### Step 1.2: List and Examine Images

```bash
# List all images and note the nginx image details
sudo docker images

# Get detailed information about the nginx image
sudo docker image inspect nginx:latest | head -20
```

**Expected Output:**
```
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
nginx        latest    605c77e624dd   2 weeks ago   141MB
```

**📝 Note:** Record the IMAGE ID from the output above - you'll need it for the next steps.

### Step 1.3: Tag Image by Image ID

```bash
# Replace IMAGE_ID with the actual ID from your nginx image
IMAGE_ID=$(sudo docker images nginx:latest --format "{{.ID}}")
echo "Working with Image ID: $IMAGE_ID"

# Tag the image using Image ID
sudo docker tag $IMAGE_ID demo/nginx_img:version1.0

# Verify the new tag was created
sudo docker images demo/nginx_img
```

**Expected Output:**
```
REPOSITORY       TAG         IMAGE ID       CREATED       SIZE
demo/nginx_img   version1.0  605c77e624dd   2 weeks ago   141MB
```

**🔍 Verification:** Notice that both nginx:latest and demo/nginx_img:version1.0 have the same Image ID.

### Step 1.4: Tag Image by Name

```bash
# Tag the image using the image name
sudo docker tag nginx demo/nginx_img:version2.0

# List images to see the new tag
sudo docker images demo/nginx_img
```

**Expected Output:**
```
REPOSITORY       TAG         IMAGE ID       CREATED       SIZE
demo/nginx_img   version1.0  605c77e624dd   2 weeks ago   141MB
demo/nginx_img   version2.0  605c77e624dd   2 weeks ago   141MB
```

### Step 1.5: Tag Image by Name and Tag

```bash
# Tag using both name and tag reference
sudo docker tag nginx:latest demo/nginx_img:version3.0-latest

# Verify all tags
sudo docker images | grep demo/nginx_img
```

**Expected Output:**
```
demo/nginx_img   version1.0        605c77e624dd   2 weeks ago   141MB
demo/nginx_img   version2.0        605c77e624dd   2 weeks ago   141MB
demo/nginx_img   version3.0-latest 605c77e624dd   2 weeks ago   141MB
```

### Step 1.6: Tag for Private Registry

```bash
# Tag image for a private registry (we'll create this registry later)
sudo docker tag $IMAGE_ID localhost:5000/demo/nginx_img:version4.0

# List all nginx-related images
sudo docker images | grep nginx
```

**Expected Output:**
```
nginx                              latest          605c77e624dd   2 weeks ago   141MB
demo/nginx_img                     version1.0      605c77e624dd   2 weeks ago   141MB
demo/nginx_img                     version2.0      605c77e624dd   2 weeks ago   141MB
demo/nginx_img                     version3.0-latest 605c77e624dd   2 weeks ago   141MB
localhost:5000/demo/nginx_img      version4.0      605c77e624dd   2 weeks ago   141MB
```

**✅ Module 1 Checkpoint:**
- You should now have 5 different tags pointing to the same nginx image
- All tags should have identical Image IDs
- Understanding of how tagging creates aliases, not copies

## Module 2: Docker Registry Deployment

### Learning Objectives
- Deploy a local Docker registry
- Understand registry container management
- Test basic registry functionality

### Step 2.1: Deploy Local Registry

```bash
# Start a local registry container
sudo docker run -d \
  -p 5000:5000 \
  --restart=always \
  --name $LAB_REGISTRY_NAME \
  registry:2

# Verify the registry container is running
sudo docker ps | grep registry
```

**Expected Output:**
```
CONTAINER ID   IMAGE        COMMAND                  CREATED         STATUS         PORTS                    NAMES
abc123def456   registry:2   "/entrypoint.sh /etc…"   5 seconds ago   Up 4 seconds   0.0.0.0:5000->5000/tcp   lab-registry
```

### Step 2.2: Test Registry Connectivity

```bash
# Test if the registry is accessible
curl -X GET http://localhost:5000/v2/

# Test registry catalog (should be empty initially)
curl -X GET http://localhost:5000/v2/_catalog
```

**Expected Output:**
```
{}
{"repositories":[]}
```

### Step 2.3: Push Image to Local Registry

```bash
# Use the previously tagged image for localhost registry
sudo docker push localhost:5000/demo/nginx_img:version4.0
```

**Expected Output:**
```
The push refers to repository [localhost:5000/demo/nginx_img]
d874fd2bc83b: Pushed
32ce5f6a5106: Pushed
...
version4.0: digest: sha256:abc123... size: 1234
```

### Step 2.4: Verify Image in Registry

```bash
# Check registry catalog again
curl -X GET http://localhost:5000/v2/_catalog

# Check tags for our image
curl -X GET http://localhost:5000/v2/demo/nginx_img/tags/list
```

**Expected Output:**
```
{"repositories":["demo/nginx_img"]}
{"name":"demo/nginx_img","tags":["version4.0"]}
```

**✅ Module 2 Checkpoint:**
- Local registry is running on port 5000
- Successfully pushed an image to the local registry
- Registry API responses confirm image storage

## Module 3: Registry Configuration

### Learning Objectives
- Configure registry with environment variables
- Create custom registry configuration files
- Understand registry storage and networking options

### Step 3.1: Stop Current Registry

```bash
# Stop and remove the current registry container
sudo docker container stop $LAB_REGISTRY_NAME
sudo docker container rm $LAB_REGISTRY_NAME

# Verify removal
sudo docker ps -a | grep registry || echo "Registry container removed successfully"
```

### Step 3.2: Configure Registry with Environment Variables

```bash
# Create registry with custom root directory using environment variables
sudo docker run -d \
  -p 5000:5000 \
  --restart=always \
  --name ${LAB_REGISTRY_NAME}-env \
  -e REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY=/var/lib/registry/custom \
  -v ~/docker-lab/registry-data:/var/lib/registry/custom \
  registry:2

# Verify the container is running with custom configuration
sudo docker ps | grep registry
sudo docker inspect ${LAB_REGISTRY_NAME}-env | grep -A5 "Env"
```

### Step 3.3: Create Custom Configuration File

```bash
# Navigate to config directory
cd ~/docker-lab/config

# Create a comprehensive config.yml file
cat > config.yml << 'EOF'
version: 0.1
log:
  fields:
    service: registry
  level: info
storage:
  cache:
    blobdescriptor: inmemory
  filesystem:
    rootdirectory: /var/lib/registry
  delete:
    enabled: true
http:
  addr: :5000
  headers:
    X-Content-Type-Options: [nosniff]
    Access-Control-Allow-Origin: ['*']
    Access-Control-Allow-Methods: ['HEAD', 'GET', 'OPTIONS', 'DELETE']
    Access-Control-Allow-Headers: ['Authorization', 'Accept', 'Cache-Control']
health:
  storagedriver:
    enabled: true
    interval: 10s
    threshold: 3
EOF

# Display the configuration file
echo "Configuration file created:"
cat config.yml
```

### Step 3.4: Deploy Registry with Custom Configuration

```bash
# Stop the environment variable configured registry
sudo docker container stop ${LAB_REGISTRY_NAME}-env
sudo docker container rm ${LAB_REGISTRY_NAME}-env

# Run registry with custom configuration file
sudo docker run -d \
  -p 5000:5000 \
  --restart=always \
  --name ${LAB_REGISTRY_NAME}-config \
  -v ~/docker-lab/config/config.yml:/etc/docker/registry/config.yml \
  -v ~/docker-lab/registry-data:/var/lib/registry \
  registry:2

# Verify the registry is running
sudo docker ps | grep registry

# Test the registry functionality
curl -X GET http://localhost:5000/v2/
```

**Expected Output:**
```
CONTAINER ID   IMAGE        COMMAND                  CREATED         STATUS         PORTS                    NAMES
def456ghi789   registry:2   "/entrypoint.sh /etc…"   5 seconds ago   Up 4 seconds   0.0.0.0:5000->5000/tcp   lab-registry-config

{}
```

**✅ Module 3 Checkpoint:**
- Successfully configured registry with environment variables
- Created and deployed custom configuration file
- Registry is running with enhanced configuration including CORS headers

## Module 4: Registry Authentication

### Learning Objectives
- Implement HTTP basic authentication for registry
- Create user credentials for registry access
- Test authenticated registry operations

### Step 4.1: Create Authentication Directory and Credentials

```bash
# Navigate to auth directory
cd ~/docker-lab/auth

# Create htpasswd file with username and password
# Replace 'labuser' and 'labpassword' with your desired credentials
sudo docker run --rm --entrypoint htpasswd \
  httpd:2.4 -Bbn labuser labpassword > htpasswd

# Verify the htpasswd file was created
echo "Authentication file created:"
cat htpasswd
```

**Expected Output:**
```
labuser:$2y$05$abc123def456...
```

### Step 4.2: Update Registry Configuration for Authentication

```bash
# Create enhanced config file with authentication
cd ~/docker-lab/config

cat > config-auth.yml << 'EOF'
version: 0.1
log:
  fields:
    service: registry
  level: info
storage:
  cache:
    blobdescriptor: inmemory
  filesystem:
    rootdirectory: /var/lib/registry
  delete:
    enabled: true
http:
  addr: :5000
  headers:
    X-Content-Type-Options: [nosniff]
auth:
  htpasswd:
    realm: "Registry Realm"
    path: /auth/htpasswd
health:
  storagedriver:
    enabled: true
    interval: 10s
    threshold: 3
EOF

echo "Enhanced configuration with authentication:"
cat config-auth.yml
```

### Step 4.3: Deploy Authenticated Registry

```bash
# Stop current registry
sudo docker container stop ${LAB_REGISTRY_NAME}-config
sudo docker container rm ${LAB_REGISTRY_NAME}-config

# Run registry with authentication
sudo docker run -d \
  -p 5000:5000 \
  --restart=always \
  --name ${LAB_REGISTRY_NAME}-auth \
  -v ~/docker-lab/config/config-auth.yml:/etc/docker/registry/config.yml \
  -v ~/docker-lab/auth:/auth \
  -v ~/docker-lab/registry-data:/var/lib/registry \
  registry:2

# Verify the registry is running
sudo docker ps | grep registry
```

### Step 4.4: Test Authentication

```bash
# Test unauthenticated access (should fail)
echo "Testing unauthenticated access:"
curl -X GET http://localhost:5000/v2/_catalog

# Login to the registry
echo "Logging in to registry:"
sudo docker login localhost:5000
# Enter username: labuser
# Enter password: labpassword

# Test authenticated access
echo "Testing authenticated access:"
curl -u labuser:labpassword -X GET http://localhost:5000/v2/_catalog
```

**Expected Outputs:**
```
# Unauthenticated (should show authentication required):
{"errors":[{"code":"UNAUTHORIZED"...}]}

# Authenticated:
Login Succeeded
{"repositories":[]}
```

**✅ Module 4 Checkpoint:**
- Successfully implemented HTTP basic authentication
- Created user credentials using htpasswd
- Verified authentication is working correctly

## Module 5: Docker Hub Operations

### Learning Objectives
- Create and push custom applications to Docker Hub
- Manage Docker Hub repositories
- Implement version tagging strategies

### Step 5.1: Create Sample Python Application

```bash
# Navigate to apps directory
cd ~/docker-lab/apps
mkdir python-webapp
cd python-webapp

# Create Python Flask application
cat > app.py << 'EOF'
from flask import Flask, jsonify
import os
import socket
import datetime

app = Flask(__name__)

@app.route("/")
def hello():
    html = """
    <h3>Hello from Docker Lab!</h3>
    <p><b>Hostname:</b> {hostname}</p>
    <p><b>Environment:</b> {env}</p>
    <p><b>Timestamp:</b> {timestamp}</p>
    <p><b>Version:</b> {version}</p>
    """
    return html.format(
        hostname=socket.gethostname(),
        env=os.getenv("ENVIRONMENT", "development"),
        timestamp=datetime.datetime.now().isoformat(),
        version=os.getenv("APP_VERSION", "1.0.0")
    )

@app.route("/health")
def health():
    return jsonify({
        "status": "healthy",
        "hostname": socket.gethostname(),
        "timestamp": datetime.datetime.now().isoformat()
    })

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=80, debug=True)
EOF

# Create requirements.txt
cat > requirements.txt << 'EOF'
Flask==2.3.3
Werkzeug==2.3.7
EOF

echo "Python application created successfully"
ls -la
```

### Step 5.2: Create Dockerfile

```bash
# Create optimized Dockerfile
cat > Dockerfile << 'EOF'
FROM python:3.9-slim

# Set working directory
WORKDIR /app

# Copy requirements and install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Expose port
EXPOSE 80

# Set environment variables
ENV ENVIRONMENT=production
ENV APP_VERSION=1.0.0

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:80/health || exit 1

# Run application
CMD ["python", "app.py"]
EOF

echo "Dockerfile created successfully"
cat Dockerfile
```

### Step 5.3: Build Docker Image

```bash
# Build the Docker image
sudo docker build -t python-webapp:v1.0.0 .

# Tag for different environments
sudo docker tag python-webapp:v1.0.0 python-webapp:latest
sudo docker tag python-webapp:v1.0.0 python-webapp:dev
sudo docker tag python-webapp:v1.0.0 python-webapp:prod

# List the created images
sudo docker images | grep python-webapp
```

**Expected Output:**
```
python-webapp   v1.0.0   abc123def456   30 seconds ago   150MB
python-webapp   latest   abc123def456   30 seconds ago   150MB
python-webapp   dev      abc123def456   30 seconds ago   150MB
python-webapp   prod     abc123def456   30 seconds ago   150MB
```

### Step 5.4: Test Application Locally

```bash
# Run the application locally
sudo docker run -d \
  --name webapp-test \
  -p 8080:80 \
  -e ENVIRONMENT=testing \
  python-webapp:latest

# Wait for container to start
sleep 5

# Test the application
curl http://localhost:8080/
curl http://localhost:8080/health

# Stop and remove test container
sudo docker stop webapp-test
sudo docker rm webapp-test
```

### Step 5.5: Push to Docker Hub

**Note:** You need a Docker Hub account for this step. If you don't have one, create it at https://hub.docker.com

```bash
# Login to Docker Hub
sudo docker login

# Tag image for Docker Hub (replace 'yourusername' with your Docker Hub username)
read -p "Enter your Docker Hub username: " DOCKER_USERNAME
sudo docker tag python-webapp:v1.0.0 $DOCKER_USERNAME/python-webapp:v1.0.0
sudo docker tag python-webapp:v1.0.0 $DOCKER_USERNAME/python-webapp:latest

# Push to Docker Hub
sudo docker push $DOCKER_USERNAME/python-webapp:v1.0.0
sudo docker push $DOCKER_USERNAME/python-webapp:latest

echo "Images pushed to Docker Hub successfully"
```

**Expected Output:**
```
The push refers to repository [docker.io/yourusername/python-webapp]
abc123def456: Pushed
...
v1.0.0: digest: sha256:abc123... size: 1234
latest: digest: sha256:abc123... size: 1234
```

**✅ Module 5 Checkpoint:**
- Created a custom Python Flask application
- Built Docker image with proper tagging strategy
- Successfully pushed images to Docker Hub
- Tested application functionality

## Module 6: Local Registry Operations

### Learning Objectives
- Push and pull images from local registry
- Manage local registry content
- Implement registry backup and restore procedures

### Step 6.1: Push Images to Local Registry

```bash
# Tag images for local registry
sudo docker tag python-webapp:v1.0.0 localhost:5000/python-webapp:v1.0.0
sudo docker tag python-webapp:latest localhost:5000/python-webapp:latest
sudo docker tag nginx:latest localhost:5000/nginx:latest

# Push to local registry (authentication required)
sudo docker push localhost:5000/python-webapp:v1.0.0
sudo docker push localhost:5000/python-webapp:latest
sudo docker push localhost:5000/nginx:latest
```

### Step 6.2: Verify Registry Content

```bash
# Check registry catalog
curl -u labuser:labpassword -X GET http://localhost:5000/v2/_catalog

# Check tags for each repository
curl -u labuser:labpassword -X GET http://localhost:5000/v2/python-webapp/tags/list
curl -u labuser:labpassword -X GET http://localhost:5000/v2/nginx/tags/list
```

**Expected Output:**
```
{"repositories":["nginx","python-webapp"]}
{"name":"python-webapp","tags":["latest","v1.0.0"]}
{"name":"nginx","tags":["latest"]}
```

### Step 6.3: Test Pull from Local Registry

```bash
# Remove local images to test pulling from registry
sudo docker image rm python-webapp:v1.0.0
sudo docker image rm python-webapp:latest
sudo docker image rm localhost:5000/python-webapp:v1.0.0
sudo docker image rm localhost:5000/python-webapp:latest

# Pull from local registry
sudo docker pull localhost:5000/python-webapp:v1.0.0
sudo docker pull localhost:5000/python-webapp:latest

# Verify images were pulled
sudo docker images | grep python-webapp
```

### Step 6.4: Registry Data Backup

```bash
# Create backup of registry data
cd ~/docker-lab
sudo tar -czf registry-backup-$(date +%Y%m%d-%H%M%S).tar.gz registry-data/

# List backup files
ls -la registry-backup-*.tar.gz
```

**✅ Module 6 Checkpoint:**
- Successfully pushed multiple images to local registry
- Verified registry content through API
- Tested pull operations from local registry
- Created registry data backup

## Module 7: Image Inspection and Management

### Learning Objectives
- Inspect Docker images for detailed information
- Remove images safely and efficiently
- Understand image layers and dependencies

### Step 7.1: Pull Test Images

```bash
# Pull various images for inspection
sudo docker pull ubuntu:20.04
sudo docker pull alpine:latest
sudo docker pull redis:latest

# List all images
sudo docker images
```

### Step 7.2: Detailed Image Inspection

```bash
# Inspect nginx image in detail
echo "=== NGINX IMAGE INSPECTION ==="
sudo docker image inspect nginx:latest

# Extract specific information using formatting
echo "=== IMAGE METADATA ==="
sudo docker image inspect nginx:latest --format '{{.Id}}'
sudo docker image inspect nginx:latest --format '{{.Created}}'
sudo docker image inspect nginx:latest --format '{{.Size}}'
sudo docker image inspect nginx:latest --format '{{.Architecture}}'

# Show image layers
echo "=== IMAGE LAYERS ==="
sudo docker history nginx:latest
```

### Step 7.3: Image Size Analysis

```bash
# Analyze image sizes
echo "=== IMAGE SIZE COMPARISON ==="
sudo docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}" | sort -k3 -h

# Show disk usage by Docker
sudo docker system df
sudo docker system df -v
```

### Step 7.4: Remove Individual Images

```bash
# Remove images by different methods

# Method 1: Remove by repository and tag
sudo docker image rm ubuntu:20.04

# Method 2: Remove by Image ID
ALPINE_ID=$(sudo docker images alpine:latest --format "{{.ID}}")
sudo docker image rm $ALPINE_ID

# Method 3: Force remove (if image is in use)
sudo docker image rm --force redis:latest
```

### Step 7.5: Advanced Image Cleanup

```bash
# Show dangling images (untagged)
sudo docker images -f "dangling=true"

# Remove all dangling images
sudo docker image prune

# Remove all unused images (be careful with this!)
# sudo docker image prune -a  # Uncomment if you want to remove all unused images

# Remove images older than 24 hours
sudo docker image prune -a --filter "until=24h"
```

**✅ Module 7 Checkpoint:**
- Performed detailed image inspection
- Analyzed image sizes and layers
- Successfully removed images using various methods
- Cleaned up dangling and unused images

## Module 8: Advanced Image Operations

### Learning Objectives
- Work with image digests for reproducible pulls
- Implement image signing and verification
- Practice bulk image operations

### Step 8.1: Working with Image Digests

```bash
# Pull image and get digest information
sudo docker pull ubuntu:22.04

# Get image digest
UBUNTU_DIGEST=$(sudo docker image ls --digests ubuntu:22.04 --format "{{.Digest}}")
echo "Ubuntu digest: $UBUNTU_DIGEST"

# Pull by digest for reproducible deployment
sudo docker pull ubuntu@$UBUNTU_DIGEST

# Tag the digest-pulled image
sudo docker tag ubuntu@$UBUNTU_DIGEST ubuntu:digest-test
```

### Step 8.2: Bulk Image Operations

```bash
# Pull multiple images for bulk operations
sudo docker pull busybox:latest
sudo docker pull hello-world:latest
sudo docker pull httpd:latest

# List all images with specific format
echo "=== ALL IMAGES ==="
sudo docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.ID}}\t{{.CreatedSince}}\t{{.Size}}"

# Get all image IDs
ALL_IMAGES=$(sudo docker images -q)
echo "Total images: $(echo $ALL_IMAGES | wc -w)"
```

### Step 8.3: Image Export and Import

```bash
# Export an image to tar file
sudo docker save -o ~/docker-lab/python-webapp.tar python-webapp:latest

# Verify export
ls -lh ~/docker-lab/python-webapp.tar

# Remove image and import it back
sudo docker image rm python-webapp:latest
sudo docker load -i ~/docker-lab/python-webapp.tar

# Verify import
sudo docker images python-webapp
```

### Step 8.4: Registry Content Management

```bash
# Delete image from local registry (requires registry with delete enabled)
curl -u labuser:labpassword -X DELETE \
  "http://localhost:5000/v2/nginx/manifests/latest"

# Run garbage collection on registry
sudo docker exec ${LAB_REGISTRY_NAME}-auth \
  /bin/registry garbage-collect /etc/docker/registry/config.yml

# Verify deletion
curl -u labuser:labpassword -X GET http://localhost:5000/v2/_catalog
```

**✅ Module 8 Checkpoint:**
- Worked with image digests for reproducible deployments
- Performed bulk image operations
- Successfully exported and imported images
- Managed registry content with deletion and cleanup

## Lab Cleanup

### Step 1: Stop and Remove Containers

```bash
# Stop all running containers from this lab
sudo docker stop $(sudo docker ps -q --filter "name=lab-registry") 2>/dev/null || true
sudo docker stop $(sudo docker ps -q --filter "name=webapp") 2>/dev/null || true

# Remove all containers from this lab
sudo docker container rm $(sudo docker ps -a -q --filter "name=lab-registry") 2>/dev/null || true
sudo docker container rm $(sudo docker ps -a -q --filter "name=webapp") 2>/dev/null || true

echo "Containers cleaned up"
```

### Step 2: Remove Images (Optional)

```bash
# Remove lab-created images (uncomment if you want to clean up)
# sudo docker image rm python-webapp:latest python-webapp:v1.0.0 2>/dev/null || true
# sudo docker image rm demo/nginx_img:version1.0 demo/nginx_img:version2.0 demo/nginx_img:version3.0-latest 2>/dev/null || true
# sudo docker image rm localhost:5000/demo/nginx_img:version4.0 2>/dev/null || true

# Remove dangling images
sudo docker image prune -f

echo "Images cleaned up"
```

### Step 3: Clean Up Files

```bash
# Navigate back to home directory
cd ~

# Remove lab directory (uncomment if you want to remove all lab files)
# rm -rf ~/docker-lab

# Or just remove temporary files
rm -f ~/docker-lab/python-webapp.tar
rm -f ~/docker-lab/registry-backup-*.tar.gz

echo "Files cleaned up"
```

### Step 4: Verify Cleanup

```bash
# Check remaining Docker resources
echo "=== REMAINING CONTAINERS ==="
sudo docker ps -a

echo "=== REMAINING IMAGES ==="
sudo docker images

echo "=== DISK USAGE ==="
sudo docker system df

echo "Lab cleanup completed successfully!"
```

## Troubleshooting Guide

### Common Issues and Solutions

#### 1. Registry Connection Issues

**Problem:** Cannot connect to local registry
```bash
# Check if registry container is running
sudo docker ps | grep registry

# Check registry logs
sudo docker logs ${LAB_REGISTRY_NAME}-auth

# Test connectivity
curl -I http://localhost:5000/v2/
```

#### 2. Authentication Problems

**Problem:** Authentication failures with local registry
```bash
# Verify htpasswd file
cat ~/docker-lab/auth/htpasswd

# Check registry configuration
sudo docker exec ${LAB_REGISTRY_NAME}-auth cat /etc/docker/registry/config.yml

# Re-login to Docker registry
sudo docker login localhost:5000
```

#### 3. Image Push/Pull Failures

**Problem:** Cannot push/pull images
```bash
# Check available disk space
df -h

# Check Docker daemon status
sudo systemctl status docker

# Restart Docker service if needed
sudo systemctl restart docker

# Retry operation with verbose output
sudo docker push localhost:5000/image:tag -v
```

#### 4. Permission Issues

**Problem:** Permission denied errors
```bash
# Check Docker group membership
groups $USER

# Add user to docker group if needed
sudo usermod -aG docker $USER

# Restart shell or logout/login
```

#### 5. Port Conflicts

**Problem:** Port 5000 already in use
```bash
# Check what's using port 5000
sudo netstat -tlnp | grep :5000

# Use different port for registry
sudo docker run -d -p 5001:5000 --name registry registry:2
```

### Best Practices Summary

1. **Image Tagging:**
   - Use semantic versioning (v1.0.0, v1.1.0)
   - Include environment tags (dev, staging, prod)
   - Use descriptive repository names

2. **Registry Management:**
   - Implement authentication for production registries
   - Regular backup of registry data
   - Monitor disk usage and implement cleanup policies

3. **Security:**
   - Use HTTPS in production environments
   - Implement proper authentication and authorization
   - Regularly update base images and dependencies

4. **Performance:**
   - Use multi-stage builds to reduce image sizes
   - Implement proper caching strategies
   - Clean up unused images and containers regularly

## Lab Completion

Congratulations! You have successfully completed the Docker Image Management and Registry Operations lab. You have gained hands-on experience with:

- ✅ Advanced Docker image tagging strategies
- ✅ Local Docker registry deployment and configuration
- ✅ Registry authentication and security
- ✅ Docker Hub integration and operations
- ✅ Image inspection and management techniques
- ✅ Advanced registry operations and maintenance

### Next Steps

Consider exploring these advanced topics:
- Docker Compose for multi-container applications
- Docker Swarm for orchestration
- Kubernetes integration with Docker registries
- CI/CD pipelines with Docker registries
- Docker registry high availability and clustering

### Lab Feedback

This lab covered comprehensive Docker image and registry management. The skills learned here are essential for:
- DevOps workflows
- Container orchestration
- Production deployment strategies
- Registry management and maintenance

Keep practicing these concepts in your own projects to reinforce your learning!