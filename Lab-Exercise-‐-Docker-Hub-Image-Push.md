## Problem Statement
You have been asked by your supervisor to push an image to Docker Hub so that it can be publicly accessed.

## Objective
In this lab, you will learn how to:
- Create a Docker image from a Dockerfile
- Login to your Docker Hub account using the docker login command
- Tag a Docker image for Docker Hub repository
- Push the image to your Docker Hub repository
- Navigate to Docker Hub to verify your published image

## Prerequisites
- Docker installed and running on your system
- A Docker Hub account (free account at https://hub.docker.com)
- Basic understanding of Docker commands
- Text editor for creating Dockerfile
- Internet connection for pushing to Docker Hub

---

## Step-by-Step Instructions

### Step 1: Creating a Docker Image from Dockerfile

**Objective:** Build a simple Docker image using a Dockerfile that we can push to Docker Hub.

**Step 1a: Create a Simple Web Application**

First, let's create a simple HTML file for our web application:

**Create index.html file:**
```cmd
echo ^<html^>^<body^>^<h1^>Hello from Docker Hub!^</h1^>^<p^>This image was pushed to Docker Hub successfully.^</p^>^</body^>^</html^> > index.html
```

**Step 1b: Create a Dockerfile**

Create a Dockerfile that will define our image:

**Create Dockerfile (no extension):**
```cmd
notepad Dockerfile
```

**Dockerfile Content:**
```dockerfile
# Use official nginx base image
FROM nginx:alpine

# Copy our HTML file to nginx default directory
COPY index.html /usr/share/nginx/html/index.html

# Expose port 80
EXPOSE 80

# Add metadata
LABEL maintainer="your-email@example.com"
LABEL description="Simple web app for Docker Hub demo"
LABEL version="1.0"

# Start nginx (default command)
CMD ["nginx", "-g", "daemon off;"]
```

**Detailed Explanation of Dockerfile:**
- `FROM nginx:alpine`: Uses the lightweight Alpine Linux version of nginx as base image
- `COPY index.html /usr/share/nginx/html/index.html`: Copies our HTML file to nginx's default web directory
- `EXPOSE 80`: Documents that the container listens on port 80
- `LABEL`: Adds metadata to the image for documentation and organization
- `CMD`: Specifies the default command to run when container starts

**Step 1c: Build the Docker Image**

**Command:**
```cmd
docker build -t my-web-app:v1.0 .
```

**Detailed Explanation:**
- `docker build`: Command to build an image from Dockerfile
- `-t my-web-app:v1.0`: Tags the image with name "my-web-app" and version "v1.0"
  - `my-web-app`: Image name
  - `v1.0`: Version tag
- `.`: Build context (current directory containing Dockerfile)

**Expected Output:**
```
[+] Building 2.3s (8/8) FINISHED
 => [internal] load build definition from Dockerfile
 => => transferring dockerfile: 234B
 => [internal] load .dockerignore
 => => transferring context: 2B
 => [internal] load metadata for docker.io/library/nginx:alpine
 => [1/2] FROM docker.io/library/nginx:alpine
 => [internal] load build context
 => => transferring context: 156B
 => [2/2] COPY index.html /usr/share/nginx/html/index.html
 => exporting to image
 => => exporting layers
 => => writing image sha256:[image_id]
 => => naming to docker.io/library/my-web-app:v1.0
```

**Verification:**
```cmd
# Check if image was created
docker images

# Test the image locally
docker run -d -p 8080:80 --name test-web-app my-web-app:v1.0
```

You should see your image in the list and be able to access it at `http://localhost:8080`.

**Clean up test container:**
```cmd
docker stop test-web-app
docker rm test-web-app
```

---

### Step 2: Use docker login Command to Login to Docker Hub Account

**Objective:** Authenticate with Docker Hub to gain permission to push images to your repositories.

**Step 2a: Prepare Your Docker Hub Credentials**

Before logging in, ensure you have:
- Docker Hub username
- Docker Hub password or Personal Access Token (recommended)

**Note:** For security, it's recommended to use Personal Access Tokens instead of passwords.

**To create a Personal Access Token:**
1. Go to https://hub.docker.com
2. Click on your profile → Account Settings
3. Security → New Access Token
4. Give it a description and appropriate permissions
5. Copy the token (you won't see it again)

**Step 2b: Login Using Interactive Method**

**Command:**
```cmd
docker login
```

**Interactive Process:**
```
Username: your-dockerhub-username
Password: [enter your password or token]
```

**Step 2c: Login Using Non-Interactive Method (Recommended for Scripts)**

**Using echo command:**
```cmd
echo your-password-or-token | docker login --username your-dockerhub-username --password-stdin
```

**Using environment variable (PowerShell):**
```powershell
$env:DOCKER_PASSWORD = "your-password-or-token"
echo $env:DOCKER_PASSWORD | docker login --username your-dockerhub-username --password-stdin
$env:DOCKER_PASSWORD = $null
```

**Detailed Explanation:**
- `docker login`: Authenticates with Docker Hub (default registry)
- `--username`: Specifies Docker Hub username
- `--password-stdin`: Reads password from standard input (more secure)
- Using echo: Pipes the password to the login command
- Environment variable method: Avoids password appearing in command history

**Expected Output:**
```
WARNING! Your password will be stored unencrypted in C:\Users\[username]\.docker\config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded
```

**Verification:**
```cmd
# Check stored authentication
type %USERPROFILE%\.docker\config.json
```

You should see Docker Hub authentication stored in the config file.

---

### Step 3: Tag the Docker Image and Push to Docker Hub Repository

**Objective:** Prepare the image with proper Docker Hub naming convention and upload it to your Docker Hub repository.

**Step 3a: Understanding Docker Hub Naming Convention**

Docker Hub images must follow the format:
- `username/repository-name:tag`
- Example: `johndoe/my-web-app:v1.0`

**Step 3b: Tag Your Image for Docker Hub**

**Command:**
```cmd
docker tag my-web-app:v1.0 your-dockerhub-username/my-web-app:v1.0
```

**Replace `your-dockerhub-username` with your actual Docker Hub username.**

**Example:**
```cmd
docker tag my-web-app:v1.0 johndoe/my-web-app:v1.0
```

**Detailed Explanation:**
- `docker tag`: Creates a new tag for an existing image
- `my-web-app:v1.0`: Source image (our locally built image)
- `johndoe/my-web-app:v1.0`: New tag following Docker Hub convention
  - `johndoe`: Docker Hub username
  - `my-web-app`: Repository name
  - `v1.0`: Version tag

**Step 3c: Create Additional Tags (Optional)**

**Create a 'latest' tag:**
```cmd
docker tag my-web-app:v1.0 your-dockerhub-username/my-web-app:latest
```

**Create multiple version tags:**
```cmd
docker tag my-web-app:v1.0 your-dockerhub-username/my-web-app:1.0.0
docker tag my-web-app:v1.0 your-dockerhub-username/my-web-app:stable
```

**Verification:**
```cmd
docker images | findstr your-dockerhub-username
```

You should see multiple tags for the same image ID.

**Step 3d: Push the Image to Docker Hub**

**Push specific version:**
```cmd
docker push your-dockerhub-username/my-web-app:v1.0
```

**Push latest tag:**
```cmd
docker push your-dockerhub-username/my-web-app:latest
```

**Push all tags at once:**
```cmd
docker push your-dockerhub-username/my-web-app --all-tags
```

**Detailed Explanation:**
- `docker push`: Uploads image layers to Docker Hub
- `username/repository:tag`: Specifies exactly which image to push
- `--all-tags`: Pushes all tags for the repository

**Expected Output:**
```
The push refers to repository [docker.io/johndoe/my-web-app]
abc123def456: Pushed
789ghi012jkl: Layer already exists
mno345pqr678: Layer already exists
v1.0: digest: sha256:abcdef123456... size: 1234
```

**Understanding the Output:**
- Each line represents a layer being pushed
- "Layer already exists" means the layer is already on Docker Hub (from base image)
- "Pushed" means new layers specific to your image
- Final line shows the digest and size of the complete image

---

### Step 4: Navigate to Docker Hub to Verify Your Published Image

**Objective:** Confirm that your image was successfully pushed and is publicly accessible on Docker Hub.

**Step 4a: Access Docker Hub Website**

1. Open your web browser
2. Go to https://hub.docker.com
3. Sign in to your account if not already logged in

**Step 4b: Navigate to Your Repositories**

**Method 1: Direct Navigation**
1. Click on your profile picture/username in the top right
2. Select "Repositories" from the dropdown menu
3. Look for "my-web-app" in your repository list

**Method 2: Direct URL**
Navigate directly to: `https://hub.docker.com/u/your-dockerhub-username`

**Step 4c: Verify Repository Details**

Once you find your repository, click on it to see:

**Repository Information:**
- Repository name: `my-web-app`
- Visibility: Public (should show a globe icon)
- Last updated: Recent timestamp
- Tags: `v1.0`, `latest`, and any other tags you pushed

**Image Details:**
- Image size
- Number of pulls (initially 0)
- Push date and time
- Architecture (likely amd64)

**Step 4d: Verify Public Accessibility**

**Test public access by trying to pull the image:**

**Logout from Docker first:**
```cmd
docker logout
```

**Remove local copies:**
```cmd
docker rmi your-dockerhub-username/my-web-app:v1.0
docker rmi your-dockerhub-username/my-web-app:latest
docker rmi my-web-app:v1.0
```

**Pull from Docker Hub (no authentication required for public images):**
```cmd
docker pull your-dockerhub-username/my-web-app:latest
```

**Expected Output:**
```
latest: Pulling from your-dockerhub-username/my-web-app
abc123def456: Pull complete
789ghi012jkl: Pull complete
mno345pqr678: Pull complete
Digest: sha256:abcdef123456...
Status: Downloaded newer image for your-dockerhub-username/my-web-app:latest
```

**Test the pulled image:**
```cmd
docker run -d -p 8080:80 --name hub-test your-dockerhub-username/my-web-app:latest
```

Visit `http://localhost:8080` to confirm the image works correctly.

**Step 4e: Share Your Public Image**

Your image is now publicly accessible! Anyone can pull it using:
```cmd
docker pull your-dockerhub-username/my-web-app:latest
```

**Docker Hub URL for sharing:**
`https://hub.docker.com/r/your-dockerhub-username/my-web-app`

---

## Step 5: Understanding Docker Hub Features and Best Practices

**Objective:** Learn about Docker Hub features and best practices for public repositories.

**Docker Hub Repository Features:**

**1. README Documentation:**
- Add description of your image
- Include usage instructions
- Document environment variables and ports
- Provide examples

**2. Automated Builds:**
- Link to GitHub repository
- Automatic builds on code changes
- Build status indicators

**3. Webhooks:**
- Notifications on image updates
- Integration with deployment systems

**4. Vulnerability Scanning:**
- Security analysis of image layers
- Reports known vulnerabilities

**Best Practices for Public Images:**

**1. Image Optimization:**
```dockerfile
# Use multi-stage builds to reduce size
FROM node:alpine AS builder
COPY package*.json ./
RUN npm install

FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
```

**2. Security Best Practices:**
- Don't include secrets or credentials
- Use official base images
- Keep images updated
- Use specific version tags

**3. Documentation:**
- Clear README with usage examples
- Document exposed ports and volumes
- Include environment variable descriptions

**Final Cleanup:**
```cmd
# Stop test container
docker stop hub-test
docker rm hub-test

# Clean up local files
del index.html
del Dockerfile
```

---

## Key Concepts Learned

1. **Dockerfile Creation**: How to create simple but effective Dockerfiles for web applications using nginx base images.

2. **Docker Hub Authentication**: Secure methods for logging into Docker Hub using both interactive and non-interactive approaches.

3. **Image Tagging Strategy**: Understanding Docker Hub naming conventions and creating multiple tags for version management.

4. **Image Publishing**: The complete workflow of pushing images to Docker Hub and making them publicly accessible.

5. **Public Repository Management**: How to verify, test, and manage public repositories on Docker Hub.

6. **Best Practices**: Security considerations, optimization techniques, and documentation standards for public images.

## Troubleshooting Tips

**If build fails:**
- Check Dockerfile syntax
- Ensure base image is available: `docker pull nginx:alpine`
- Verify files exist in build context
- Check Docker daemon is running

**If login fails:**
- Verify Docker Hub credentials
- Check internet connection
- Try using Personal Access Token instead of password
- Ensure Docker Hub account is active

**If push fails:**
- Ensure you're logged in: `docker login`
- Check image name format: `username/repository:tag`
- Verify repository name doesn't conflict with existing repos
- Check internet connection and Docker Hub status

**If image not visible on Docker Hub:**
- Wait a few minutes for propagation
- Refresh the browser page
- Check you're looking in the correct account
- Verify the push command completed successfully

## Advanced Tips

**Using Build Arguments:**
```dockerfile
ARG VERSION=1.0
LABEL version=${VERSION}
```

**Multi-platform Images:**
```cmd
docker buildx build --platform linux/amd64,linux/arm64 -t username/my-web-app:v1.0 --push .
```

**Automated Tagging:**
```cmd
set VERSION=1.0.%date:~-4,4%%date:~-10,2%%date:~-7,2%
docker tag my-web-app:v1.0 username/my-web-app:%VERSION%
```

---

## Summary

This lab demonstrated the complete workflow of creating and publishing a Docker image to Docker Hub:

1. **Built a Docker image** from a Dockerfile containing a simple web application
2. **Authenticated with Docker Hub** using secure login methods
3. **Tagged the image** following Docker Hub naming conventions
4. **Pushed the image** to Docker Hub repository
5. **Verified public accessibility** through the Docker Hub website and pull testing

You now have a publicly accessible Docker image that anyone can download and use. This workflow is fundamental for sharing applications, creating base images for teams, and contributing to the Docker community. The skills learned here apply to both personal projects and enterprise Docker image distribution strategies.