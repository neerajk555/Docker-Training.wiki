## Objective
Learn how to configure the Docker daemon to automatically start when the system boots up on Ubuntu Linux.

## Prerequisites
- Ubuntu Linux system (16.04 or later)
- Docker CE installed
- Sudo/root access to the system

## Lab Duration
Estimated time: 15-20 minutes

---

## Step 1: Verify Docker Installation

First, let's confirm that Docker is installed and check its current status.

```bash
# Check Docker version
docker --version

# Check Docker daemon status
sudo systemctl status docker
```

**Expected Output:**
- Docker version information should be displayed
- Docker service status should show whether it's active or inactive

---

## Step 2: Check Current Docker Service Configuration

Let's examine the current configuration of the Docker service.

```bash
# Check if Docker service is enabled to start on boot
sudo systemctl is-enabled docker

# List all Docker-related systemd services
sudo systemctl list-unit-files | grep docker
```

**Expected Output:**
- If Docker is already configured to start on boot, you'll see `enabled`
- If not configured, you'll see `disabled`

---

## Step 3: Enable Docker Service to Start on Boot

Configure Docker daemon to automatically start when the system boots.

```bash
# Enable Docker service to start on boot
sudo systemctl enable docker

# Verify the service is enabled
sudo systemctl is-enabled docker
```

**Expected Output:**
- Command should complete without errors
- `sudo systemctl is-enabled docker` should now return `enabled`

---

## Step 4: Start Docker Service (if not already running)

Ensure the Docker service is currently running.

```bash
# Start Docker service if it's not running
sudo systemctl start docker

# Check the status again
sudo systemctl status docker
```

**Expected Output:**
- Service should show as `active (running)`
- You should see the Docker daemon process information

---

## Step 5: Enable Docker Socket (Optional but Recommended)

Enable the Docker socket for better integration with systemd.

```bash
# Enable Docker socket
sudo systemctl enable docker.socket

# Start Docker socket
sudo systemctl start docker.socket

# Verify socket status
sudo systemctl status docker.socket
```

**Expected Output:**
- Docker socket should be enabled and active
- This allows Docker to be started on-demand when needed

---

## Step 6: Test Docker Functionality

Verify that Docker is working correctly with your user account.

```bash
# Test Docker with a simple command (may require sudo if user not in docker group)
sudo docker run hello-world

# Check running containers
sudo docker ps

# Check Docker system information
sudo docker system info
```

**Expected Output:**
- Hello World container should run successfully
- System info should display Docker configuration details

---

## Step 7: Add User to Docker Group (Optional)

To run Docker commands without sudo, add your user to the docker group.

```bash
# Add current user to docker group
sudo usermod -aG docker $USER

# Verify user is added to docker group
groups $USER

# Log out and log back in, or use newgrp to activate the group
newgrp docker

# Test Docker command without sudo
docker run hello-world
```

**Expected Output:**
- User should be listed in the docker group
- Docker commands should work without sudo after re-login

---

## Step 8: Verify Boot Configuration

Test that Docker will start automatically on system boot.

```bash
# Reboot the system to test auto-start
sudo reboot
```

After the system reboots:

```bash
# Check Docker service status immediately after boot
sudo systemctl status docker

# Verify Docker is running
docker version
```

**Expected Output:**
- Docker service should be active and running automatically
- Docker version command should work without manually starting the service

---

## Step 9: Configure Docker Daemon Options (Advanced)

Optionally configure Docker daemon startup options by creating or editing the daemon configuration file.

```bash
# Create Docker daemon configuration directory if it doesn't exist
sudo mkdir -p /etc/docker

# Create or edit daemon.json configuration file
sudo nano /etc/docker/daemon.json
```

Add the following configuration (example):

```json
{
  "storage-driver": "overlay2",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
```

After editing:

```bash
# Reload systemd daemon
sudo systemctl daemon-reload

# Restart Docker service to apply changes
sudo systemctl restart docker

# Verify Docker is still running with new configuration
sudo systemctl status docker
```

---

## Step 10: Verification and Testing

Perform final verification that everything is configured correctly.

```bash
# Check all Docker-related services
sudo systemctl list-units --all | grep docker

# Verify Docker daemon configuration
docker system info

# Test with a container
docker run --rm alpine echo "Docker is configured to start on boot!"
```

---

## Troubleshooting

### Common Issues and Solutions

**Issue 1: Permission Denied**
```bash
# Solution: Add user to docker group or use sudo
sudo usermod -aG docker $USER
```

**Issue 2: Docker service fails to start**
```bash
# Check service logs
sudo journalctl -u docker.service

# Check Docker daemon logs
sudo tail -f /var/log/docker.log
```

**Issue 3: Configuration errors**
```bash
# Validate daemon.json syntax
sudo docker daemon --validate

# Reset to default configuration
sudo rm /etc/docker/daemon.json
sudo systemctl restart docker
```

---

## Verification Checklist

- [ ] Docker version command works
- [ ] Docker service is enabled for boot (`sudo systemctl is-enabled docker` returns `enabled`)
- [ ] Docker service is currently running (`sudo systemctl status docker` shows active)
- [ ] Docker socket is enabled (optional)
- [ ] User can run Docker commands (with or without sudo)
- [ ] Docker starts automatically after system reboot
- [ ] Test container runs successfully

---

## Summary

You have successfully configured the Docker daemon to start automatically on boot. Key points:

1. **systemctl enable docker** - Configures Docker to start on boot
2. **systemctl start docker** - Starts Docker service immediately
3. **Docker socket** - Enables on-demand Docker starting
4. **User group membership** - Allows running Docker without sudo
5. **Configuration file** - Customizes Docker daemon behavior

The Docker daemon will now automatically start every time your Ubuntu system boots up, ensuring Docker is always available for your containerized applications.

---

## Next Steps

- Explore Docker Compose for multi-container applications
- Learn about Docker Swarm for orchestration
- Practice creating custom Docker images
- Study Docker networking and volume management