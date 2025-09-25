## Overview
This exercise will guide you through installing Docker Engine on an Ubuntu machine using the official Docker repository. This method ensures you get the latest version and proper updates.

## Prerequisites
- Ubuntu 18.04 LTS (Bionic Beaver) or later
- Terminal access with sudo privileges
- Internet connection
- Basic familiarity with command line

## Learning Objectives
By completing this exercise, you will:
- Understand Docker installation requirements
- Learn to add external repositories to Ubuntu
- Successfully install and configure Docker
- Verify Docker installation and run your first container

---

## Step 1: Update System Packages

First, update your existing package database to ensure you have the latest package information.

```bash
sudo apt update
```

**Expected Output:** You should see package lists being downloaded and updated.

---

## Step 2: Install Required Dependencies

Install packages that allow apt to use repositories over HTTPS:

```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```

**What these packages do:**
- `apt-transport-https`: Allows apt to download via HTTPS
- `ca-certificates`: Contains certificate authorities for SSL verification
- `curl`: Command line tool for transferring data
- `software-properties-common`: Provides scripts for managing software repositories

---

## Step 3: Add Docker's Official GPG Key

Add Docker's official GPG key to verify package authenticity:

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

**Verification:** Check that the key was added successfully:

```bash
ls -la /usr/share/keyrings/docker-archive-keyring.gpg
```

You should see the keyring file with proper permissions.

---

## Step 4: Add Docker Repository

Add the Docker repository to your system's software repository list:

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

**What this command does:**
- Adds Docker's repository for your Ubuntu version
- Uses your system architecture (amd64, arm64, etc.)
- Specifies the stable release channel

---

## Step 5: Update Package Database Again

Update apt package cache to include Docker packages:

```bash
sudo apt update
```

**Verification:** You should see Docker packages being fetched from the new repository.

---

## Step 6: Install Docker Engine

Install Docker Engine, containerd, and Docker Compose:

```bash
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**Components being installed:**
- `docker-ce`: Docker Community Edition engine
- `docker-ce-cli`: Docker command line interface
- `containerd.io`: Container runtime
- `docker-buildx-plugin`: Extended build capabilities
- `docker-compose-plugin`: Docker Compose functionality

---

## Step 7: Verify Docker Installation

Check if Docker service is running:

```bash
sudo systemctl status docker
```

**Expected Output:** You should see Docker service as "active (running)".

Check Docker version:

```bash
docker --version
```

**Expected Output:** Something like "Docker version 24.0.x, build xxxxx"

---

## Step 8: Enable Docker to Start on Boot

Enable Docker service to start automatically on system boot:

```bash
sudo systemctl enable docker
```

**Verification:** 
```bash
sudo systemctl is-enabled docker
```
Should return "enabled".

---

## Step 9: Add Your User to Docker Group (Optional but Recommended)

Add your user to the docker group to run Docker commands without sudo:

```bash
sudo usermod -aG docker $USER
```

**Important:** You need to log out and log back in (or restart) for this change to take effect.

**Verification after re-login:**
```bash
groups $USER
```
You should see "docker" listed among your groups.

---

## Step 10: Test Docker Installation

Run the Docker hello-world container to verify everything is working:

```bash
docker run hello-world
```

**Expected Behavior:**
1. Docker will download the hello-world image (if not present)
2. Create a container from the image
3. Run the container, which prints a welcome message
4. Container exits

**Expected Output:** A message starting with "Hello from Docker!" followed by explanation of what happened.

---

## Step 11: Run a More Advanced Test

Test with an interactive Ubuntu container:

```bash
docker run -it ubuntu:latest /bin/bash
```

**What happens:**
- Downloads latest Ubuntu image
- Runs it interactively (`-it` flags)
- Starts bash shell inside container

**Inside the container, try:**
```bash
cat /etc/os-release
exit
```

This shows you're running inside an Ubuntu container. Type `exit` to leave the container.

---

## Step 12: View Docker Information

Get detailed information about your Docker installation:

```bash
docker info
```

**Key information to note:**
- Storage driver
- Number of containers/images
- Docker version
- System information

---

## Troubleshooting Common Issues

### Issue 1: Permission Denied Error
If you get permission denied when running Docker commands:
- Ensure you've added your user to the docker group (Step 9)
- Log out and log back in
- Or use `sudo` with Docker commands

### Issue 2: Docker Service Not Running
If Docker service is not active:
```bash
sudo systemctl start docker
sudo systemctl status docker
```

### Issue 3: Repository Not Found
If you get repository errors:
- Check your internet connection
- Verify the repository was added correctly:
```bash
cat /etc/apt/sources.list.d/docker.list
```

### Issue 4: Old Docker Version Conflicts
If you have old Docker packages installed:
```bash
sudo apt remove docker docker-engine docker.io containerd runc
```
Then repeat the installation process.

---

## Cleanup and Next Steps

### View Downloaded Images
```bash
docker images
```

### Remove Test Containers (Optional)
```bash
docker ps -a  # List all containers
docker rm $(docker ps -aq)  # Remove all stopped containers
```

### Remove Test Images (Optional)
```bash
docker rmi hello-world ubuntu:latest
```

---

## Verification Checklist

- [ ] Docker service is running and enabled
- [ ] Docker version command works
- [ ] Hello-world container ran successfully
- [ ] User added to docker group (if desired)
- [ ] Can run containers without sudo (if user added to group)
- [ ] Docker info command shows system details

---

## Summary

You have successfully installed Docker on Ubuntu! You can now:
- Create and run containers
- Build custom images
- Use Docker Compose for multi-container applications
- Explore the Docker ecosystem

## Next Learning Steps

1. Learn basic Docker commands (`docker run`, `docker build`, `docker ps`)
2. Understand Dockerfiles and image creation
3. Explore Docker Compose for multi-container applications
4. Learn about Docker volumes and networking
5. Practice with real-world containerization scenarios

---

**Exercise Complete!** 🐳

Docker is now ready to use on your Ubuntu system. Remember to check the [official Docker documentation](https://docs.docker.com/) for advanced usage and best practices.