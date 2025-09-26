## Lab Overview

This comprehensive lab exercise will guide you through the process of creating a custom Docker image using a Dockerfile. You'll learn how to write Dockerfile instructions, build images, and manage the image creation process effectively. This lab covers both basic and advanced Dockerfile concepts with practical, real-world examples.

## Learning Objectives

By the end of this lab, you will be able to:
- Understand the structure and syntax of a Dockerfile
- Write effective Dockerfile instructions for various scenarios
- Build Docker images from Dockerfiles using the `docker build` command
- Tag and manage custom Docker images
- Implement Docker best practices for image optimization
- Troubleshoot common Dockerfile build issues
- Create multi-stage builds for production-ready images

## Prerequisites

- Docker installed on your system (Docker Desktop for Windows/Mac or Docker Engine for Linux)
- Basic understanding of command-line interface
- Administrative privileges on your system
- Text editor (VS Code, nano, vim, or any preferred editor)
- Basic understanding of Linux commands
- Familiarity with at least one programming language (examples use Python and Node.js)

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

## Exercise 1: Creating Your First Simple Dockerfile

### Step 1.1: Create a Working Directory

First, let's create a dedicated directory for our Dockerfile project:

```bash
# Create a new directory for the lab
mkdir docker-image-lab
cd docker-image-lab

# Create a subdirectory for our first exercise
mkdir simple-web-app
cd simple-web-app
```

**Explanation:** 
Creating a dedicated directory helps organize your Docker projects and keeps related files together. This is a best practice for managing multiple Docker projects.

### Step 1.2: Create a Simple HTML File

Create a basic HTML file that our web server will serve:

```bash
# Create an HTML file (Windows)
echo ^<html^>^<head^>^<title^>My Docker App^</title^>^</head^>^<body^>^<h1^>Hello from Docker!^</h1^>^<p^>This is my first Docker image.^</p^>^</body^>^</html^> > index.html
```

**For Linux/Mac users:**
```bash
cat > index.html << EOF
<html>
<head>
    <title>My Docker App</title>
</head>
<body>
    <h1>Hello from Docker!</h1>
    <p>This is my first Docker image.</p>
</body>
</html>
EOF
```

**Explanation:**
This HTML file will be served by our web server running inside the Docker container. It's a simple static page to demonstrate the concept.

### Step 1.3: Create Your First Dockerfile

Create a file named `Dockerfile` (no extension) with the following content:

```dockerfile
# Use the official nginx image as the base image
FROM nginx:alpine

# Set metadata for the image
LABEL maintainer="your-email@example.com"
LABEL version="1.0"
LABEL description="Simple web application using nginx"

# Copy our HTML file to the nginx web directory
COPY index.html /usr/share/nginx/html/

# Expose port 80 for web traffic
EXPOSE 80

# The CMD instruction is inherited from the base nginx image
# It starts the nginx server automatically
```

**Explanation of Dockerfile Instructions:**

- **FROM**: Specifies the base image. We're using nginx:alpine, which is a lightweight version of nginx
- **LABEL**: Adds metadata to the image. This is useful for documentation and image management
- **COPY**: Copies files from the host system to the container filesystem
- **EXPOSE**: Documents which port the container will use (doesn't actually publish the port)

### Step 1.4: Build Your First Docker Image

Now let's build the Docker image from our Dockerfile:

```bash
# Build the image with a tag
docker build -t my-web-app:v1.0 .
```

**Expected Output:**
```
[+] Building 2.1s (8/8) FINISHED
 => [internal] load build definition from Dockerfile
 => => transferring dockerfile: 234B
 => [internal] load .dockerignore
 => => transferring context: 2B
 => [internal] load metadata for docker.io/library/nginx:alpine
 => [1/2] FROM docker.io/library/nginx:alpine
 => [internal] load build context
 => => transferring context: 297B
 => [2/2] COPY index.html /usr/share/nginx/html/
 => exporting to image
 => => exporting layers
 => => writing image sha256:abc123...
 => => naming to docker.io/library/my-web-app:v1.0
```

**Explanation:**
- The `.` at the end specifies the build context (current directory)
- `-t` flag tags the image with a name and version
- Docker downloads the base image if not already present
- Each instruction in the Dockerfile creates a new layer

### Step 1.5: Verify the Image Creation

Check that your image was created successfully:

```bash
# List all Docker images
docker images

# Filter to show only our image
docker images my-web-app
```

**Expected Output:**
```
REPOSITORY    TAG       IMAGE ID       CREATED         SIZE
my-web-app    v1.0      abc123def456   2 minutes ago   41MB
```

### Step 1.6: Run a Container from Your Custom Image

Test your newly created image by running a container:

```bash
# Run the container and map port 8080 to container port 80
docker run -d -p 8080:80 --name my-web-container my-web-app:v1.0
```

**Explanation:**
- `-d` runs the container in detached mode (in the background)
- `-p 8080:80` maps host port 8080 to container port 80
- `--name` assigns a friendly name to the container

### Step 1.7: Test Your Web Application

Open your web browser and navigate to `http://localhost:8080` or use curl:

```bash
# Test with curl
curl http://localhost:8080
```

You should see your HTML page displayed.

### Step 1.8: Clean Up

Stop and remove the container:

```bash
# Stop the container
docker stop my-web-container

# Remove the container
docker rm my-web-container
```

---

## Exercise 2: Building a Python Web Application Image

### Step 2.1: Create Project Structure

Navigate back to your main lab directory and create a new project:

```bash
# Go back to the main lab directory
cd ..
mkdir python-web-app
cd python-web-app
```

### Step 2.2: Create a Python Application

Create a simple Flask web application:

**requirements.txt:**
```
Flask==2.3.3
```

**app.py:**
```python
from flask import Flask, render_template_string
import os

app = Flask(__name__)

@app.route('/')
def home():
    return render_template_string('''
    <!DOCTYPE html>
    <html>
    <head>
        <title>Python Docker App</title>
        <style>
            body { font-family: Arial, sans-serif; margin: 40px; }
            .container { max-width: 600px; margin: 0 auto; }
            .info { background: #f0f8ff; padding: 20px; border-radius: 8px; }
        </style>
    </head>
    <body>
        <div class="container">
            <h1>🐍 Python Flask App in Docker</h1>
            <div class="info">
                <h3>Application Information:</h3>
                <p><strong>Python Version:</strong> {{ python_version }}</p>
                <p><strong>Hostname:</strong> {{ hostname }}</p>
                <p><strong>Environment:</strong> {{ environment }}</p>
            </div>
        </div>
    </body>
    </html>
    ''', 
    python_version=os.sys.version,
    hostname=os.uname().nodename if hasattr(os, 'uname') else 'Windows',
    environment=os.environ.get('ENVIRONMENT', 'development')
    )

@app.route('/health')
def health():
    return {'status': 'healthy', 'message': 'Application is running correctly'}

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=False)
```

### Step 2.3: Create an Advanced Dockerfile

Create a more sophisticated Dockerfile for the Python application:

```dockerfile
# Use Python 3.11 slim image as base
FROM python:3.11-slim

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV ENVIRONMENT=production

# Set work directory
WORKDIR /app

# Install system dependencies
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        gcc \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements first for better caching
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt

# Create non-root user for security
RUN useradd --create-home --shell /bin/bash app \
    && chown -R app:app /app
USER app

# Copy application code
COPY --chown=app:app app.py .

# Expose the port the app runs on
EXPOSE 5000

# Add health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:5000/health || exit 1

# Command to run the application
CMD ["python", "app.py"]
```

**Explanation of Advanced Dockerfile Instructions:**

- **ENV**: Sets environment variables that persist in the container
- **WORKDIR**: Sets the working directory for subsequent instructions
- **RUN**: Executes commands during build time and creates new layers
- **USER**: Switches to a non-root user for security
- **HEALTHCHECK**: Defines how to test if the container is still working
- **CMD**: Specifies the default command when container starts

### Step 2.4: Build the Python Web Application Image

Build the image with verbose output to see the process:

```bash
# Build with progress output
docker build -t python-web-app:latest --progress=plain .
```

### Step 2.5: Run and Test the Python Application

```bash
# Run the Python web application
docker run -d -p 5000:5000 --name python-app python-web-app:latest

# Test the application
curl http://localhost:5000

# Test the health endpoint
curl http://localhost:5000/health

# Check container health status
docker ps
```

---

## Exercise 3: Multi-Stage Build for Production Optimization

### Step 3.1: Create a Node.js Application

Create a new directory for a Node.js application:

```bash
cd ..
mkdir node-web-app
cd node-web-app
```

**package.json:**
```json
{
  "name": "node-docker-app",
  "version": "1.0.0",
  "description": "Node.js application in Docker",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "build": "webpack --mode production"
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "nodemon": "^3.0.1",
    "webpack": "^5.88.2",
    "webpack-cli": "^5.1.4"
  }
}
```

**server.js:**
```javascript
const express = require('express');
const path = require('path');

const app = express();
const PORT = process.env.PORT || 3000;

// Serve static files
app.use(express.static('public'));

// Routes
app.get('/', (req, res) => {
    res.send(`
        <!DOCTYPE html>
        <html>
        <head>
            <title>Node.js Docker App</title>
            <style>
                body { font-family: Arial, sans-serif; margin: 40px; background: #f5f5f5; }
                .container { max-width: 800px; margin: 0 auto; background: white; padding: 30px; border-radius: 10px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
                .header { color: #333; border-bottom: 2px solid #4CAF50; padding-bottom: 10px; }
                .info { background: #e8f5e8; padding: 15px; border-radius: 5px; margin: 20px 0; }
            </style>
        </head>
        <body>
            <div class="container">
                <h1 class="header">🚀 Node.js Application in Docker</h1>
                <div class="info">
                    <h3>Container Information:</h3>
                    <p><strong>Node Version:</strong> ${process.version}</p>
                    <p><strong>Platform:</strong> ${process.platform}</p>
                    <p><strong>Architecture:</strong> ${process.arch}</p>
                    <p><strong>Process ID:</strong> ${process.pid}</p>
                    <p><strong>Uptime:</strong> ${process.uptime()} seconds</p>
                </div>
            </div>
        </body>
        </html>
    `);
});

app.get('/api/status', (req, res) => {
    res.json({
        status: 'running',
        timestamp: new Date().toISOString(),
        environment: process.env.NODE_ENV || 'development'
    });
});

app.listen(PORT, '0.0.0.0', () => {
    console.log(`Server running on port ${PORT}`);
});
```

### Step 3.2: Create Multi-Stage Dockerfile

Create a multi-stage Dockerfile for optimized production builds:

```dockerfile
# Stage 1: Build environment
FROM node:18-alpine AS builder

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install all dependencies (including devDependencies)
RUN npm ci --only=production && npm cache clean --force

# Copy source code
COPY . .

# Build the application (if you have build scripts)
# RUN npm run build

# Stage 2: Production environment
FROM node:18-alpine AS production

# Install security updates
RUN apk --no-cache upgrade

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nextjs -u 1001

# Set working directory
WORKDIR /app

# Copy built application from builder stage
COPY --from=builder --chown=nextjs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nextjs:nodejs /app/package*.json ./
COPY --from=builder --chown=nextjs:nodejs /app/server.js ./

# Switch to non-root user
USER nextjs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:3000/api/status || exit 1

# Start the application
CMD ["node", "server.js"]
```

**Explanation of Multi-Stage Build:**

- **Stage 1 (builder)**: Contains all build tools and dependencies needed to compile/build the application
- **Stage 2 (production)**: Contains only the runtime dependencies and built artifacts
- **COPY --from=builder**: Copies files from the previous stage, resulting in a smaller final image
- **Benefits**: Reduced image size, improved security (no build tools in production), faster deployment

### Step 3.3: Build and Compare Image Sizes

```bash
# Build the multi-stage image
docker build -t node-web-app:multi-stage .

# Check image sizes
docker images | grep -E "(node-web-app|python-web-app|my-web-app)"
```

**Expected Output:**
You should see the multi-stage image is smaller than a single-stage equivalent.

---

## Exercise 4: Best Practices and Optimization

### Step 4.1: Create an Optimized Dockerfile

Create a new directory for demonstrating best practices:

```bash
cd ..
mkdir optimized-app
cd optimized-app
```

Create an optimized Dockerfile that demonstrates multiple best practices:

```dockerfile
# Use specific version tags for reproducibility
FROM node:18.17.0-alpine3.18 AS base

# Add metadata
LABEL maintainer="developer@company.com" \
      version="1.0.0" \
      description="Optimized Node.js application" \
      org.opencontainers.image.source="https://github.com/company/app"

# Install security updates and necessary packages in one layer
RUN apk --no-cache upgrade && \
    apk --no-cache add \
        curl \
        dumb-init && \
    rm -rf /var/cache/apk/*

# Create application directory with proper ownership
WORKDIR /app
RUN chown node:node /app

# Switch to non-root user early
USER node

# Copy dependency files first for better layer caching
COPY --chown=node:node package*.json ./

# Install dependencies with specific flags for production
RUN npm ci --only=production --no-audit --no-fund && \
    npm cache clean --force

# Copy application code
COPY --chown=node:node . .

# Set environment variables
ENV NODE_ENV=production \
    PORT=3000

# Expose port
EXPOSE $PORT

# Add health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:$PORT/health || exit 1

# Use dumb-init to handle signals properly
ENTRYPOINT ["dumb-init", "--"]

# Start the application
CMD ["node", "server.js"]
```

**Create a .dockerignore file:**

```
node_modules
npm-debug.log
Dockerfile*
.dockerignore
.git
.gitignore
README.md
.env
coverage
.nyc_output
```

**Best Practices Demonstrated:**

1. **Specific base image tags** for reproducibility
2. **Security updates** installed first
3. **Non-root user** for security
4. **Proper layer ordering** for better caching
5. **Multi-line RUN commands** to reduce layers
6. **Health checks** for container monitoring
7. **Signal handling** with dumb-init
8. **.dockerignore** to exclude unnecessary files

---

## Common Issues and Troubleshooting

### Issue 1: Build Context Too Large

**Problem:** Docker build is slow due to large build context.

**Solution:**
- Use `.dockerignore` file to exclude unnecessary files
- Keep Dockerfile in the root of your project context
- Avoid using `/` as build context

```bash
# Check build context size
docker build --no-cache --progress=plain . 2>&1 | grep "transferring context"
```

### Issue 2: Cache Not Being Used

**Problem:** Docker rebuilds all layers even when nothing changed.

**Solution:**
- Order Dockerfile instructions from least to most frequently changing
- Copy dependency files before copying source code
- Use multi-stage builds effectively

**Example of proper ordering:**
```dockerfile
# 1. Base image (rarely changes)
FROM node:alpine

# 2. System packages (rarely changes)
RUN apk add --no-cache git

# 3. Dependencies (changes occasionally)
COPY package*.json ./
RUN npm install

# 4. Source code (changes frequently)
COPY . .
```

### Issue 3: Container Exits Immediately

**Problem:** Container stops right after starting.

**Troubleshooting steps:**
```bash
# Check container logs
docker logs <container-name>

# Run container interactively
docker run -it <image-name> /bin/sh

# Check if the main process is running in foreground
docker run <image-name> ps aux
```

### Issue 4: Permission Denied Errors

**Problem:** Application can't write files or access directories.

**Solutions:**
```dockerfile
# Ensure proper ownership
COPY --chown=user:group source dest

# Set proper permissions
RUN chmod +x /app/start.sh

# Use proper user
USER appuser
```

---

## Advanced Dockerfile Features

### Using Build Arguments

```dockerfile
# Define build arguments
ARG NODE_VERSION=18
ARG APP_ENV=production

# Use arguments
FROM node:${NODE_VERSION}-alpine
ENV ENVIRONMENT=${APP_ENV}

# Build with arguments
# docker build --build-arg NODE_VERSION=16 --build-arg APP_ENV=development -t app .
```

### Conditional Instructions

```dockerfile
ARG ENVIRONMENT=production

# Install dev dependencies only in development
RUN if [ "$ENVIRONMENT" = "development" ] ; then npm install ; else npm ci --only=production ; fi
```

### Using ONBUILD Instructions

```dockerfile
# Base image with ONBUILD
FROM node:alpine
ONBUILD COPY package*.json ./
ONBUILD RUN npm install
ONBUILD COPY . .
```

---

## Image Optimization Techniques

### 1. Use Multi-Stage Builds

```dockerfile
# Build stage
FROM node:alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
```

### 2. Minimize Layer Count

```dockerfile
# Bad: Multiple layers
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get clean

# Good: Single layer
RUN apt-get update && \
    apt-get install -y curl && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

### 3. Use Specific Base Images

```dockerfile
# Instead of
FROM ubuntu

# Use
FROM ubuntu:20.04

# Or even better, use minimal images
FROM alpine:3.18
FROM scratch  # For static binaries
```

---

## Lab Summary and Cleanup

### What You've Learned

In this comprehensive lab, you've learned:

1. **Basic Dockerfile creation** with simple instructions
2. **Advanced Dockerfile features** including multi-stage builds
3. **Best practices** for security, performance, and maintainability
4. **Troubleshooting common issues** during image building
5. **Optimization techniques** for smaller, faster images

### Clean Up Resources

Remove all containers and images created during this lab:

```bash
# Stop all running containers
docker stop $(docker ps -q)

# Remove all containers
docker rm $(docker ps -aq)

# Remove images created in this lab
docker rmi my-web-app:v1.0 python-web-app:latest node-web-app:multi-stage

# Remove unused images, containers, and networks
docker system prune -a

# Check remaining resources
docker images
docker ps -a
```

### Next Steps

To continue your Docker journey:

1. **Learn Docker Compose** for multi-container applications
2. **Explore container registries** (Docker Hub, AWS ECR, etc.)
3. **Study container orchestration** with Kubernetes or Docker Swarm
4. **Implement CI/CD pipelines** with Docker
5. **Learn about container security** and scanning

### Additional Resources

- [Docker Official Documentation](https://docs.docker.com/)
- [Dockerfile Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Docker Security Best Practices](https://docs.docker.com/engine/security/)
- [Multi-stage Build Documentation](https://docs.docker.com/develop/dev-best-practices/multistage-build/)

---

**Congratulations!** You have successfully completed the Docker Image Creation from Dockerfile lab exercise. You now have the knowledge to create efficient, secure, and maintainable Docker images for your applications.