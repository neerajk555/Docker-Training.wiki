# Docker Container Lifecycle Guide

## Overview

Docker containers follow a well-defined lifecycle with distinct states that allow for efficient resource management and container orchestration. Understanding this lifecycle is crucial for effective Docker container management.

<img width="672" height="349" alt="image" src="https://github.com/user-attachments/assets/fee52904-b894-45bd-820a-abcbfb99c5fd" />


## Container States

### 1. Created State 🟢
- **Description**: Container has been created but not yet started
- **Characteristics**:
  - Container metadata is stored
  - Filesystem layers are prepared
  - Network and storage resources are allocated
  - No processes are running inside the container
- **Memory Usage**: Minimal (only metadata)
- **Transition Commands**:
  ```bash
  docker create <image>     # Create container without starting
  docker start <container>  # Move to Running state
  ```

### 2. Running State 🔵
- **Description**: Container is actively executing with running processes
- **Characteristics**:
  - Main process (PID 1) is running
  - Container can accept network connections
  - Resources (CPU, memory, I/O) are actively consumed
  - Logs are being generated
- **Health**: Can be monitored using health checks
- **Transition Commands**:
  ```bash
  docker run <image>        # Create and start in one command
  docker pause <container>  # Move to Paused state
  docker stop <container>   # Move to Stopped state
  docker kill <container>   # Force move to Stopped state
  ```

### 3. Paused State 🟠
- **Description**: Container processes are temporarily suspended
- **Characteristics**:
  - All processes are frozen using cgroups freezer
  - Memory state is preserved
  - No CPU cycles are consumed
  - Network connections remain established but inactive
  - Useful for debugging or resource management
- **Use Cases**:
  - Debugging running containers
  - Temporary resource conservation
  - Container checkpointing scenarios
- **Transition Commands**:
  ```bash
  docker pause <container>    # Suspend all processes
  docker unpause <container>  # Resume to Running state
  ```

### 4. Stopped State 🟣
- **Description**: Container has terminated but still exists
- **Characteristics**:
  - Main process has exited (gracefully or forcefully)
  - Container filesystem persists
  - Exit code is recorded
  - Logs are still accessible
  - Resources are released but container metadata remains
- **Exit Scenarios**:
  - Normal process completion (exit code 0)
  - Application error (non-zero exit code)
  - Manual stop command
  - System shutdown
- **Transition Commands**:
  ```bash
  docker stop <container>     # Graceful shutdown (SIGTERM then SIGKILL)
  docker kill <container>     # Force shutdown (SIGKILL)
  docker start <container>    # Restart to Running state
  docker rm <container>       # Move to Deleted state
  ```

### 5. Deleted State ⚫
- **Description**: Container is completely removed from the system
- **Characteristics**:
  - All container data is permanently deleted
  - Filesystem layers are removed (if not used by other containers)
  - Network configurations are cleaned up
  - Volume mounts are detached (volumes themselves may persist)
  - This is a terminal state - no recovery possible
- **Transition Commands**:
  ```bash
  docker rm <container>           # Remove stopped container
  docker rm -f <container>        # Force remove (stop and delete)
  docker container prune          # Remove all stopped containers
  ```

## Docker Commands Reference

### Container Creation and Management
```bash
# Create container without starting
docker create --name mycontainer nginx

# Create and start container
docker run -d --name mycontainer nginx

# Start existing container
docker start mycontainer

# Stop running container (graceful)
docker stop mycontainer

# Kill running container (force)
docker kill mycontainer

# Remove stopped container
docker rm mycontainer

# Remove running container (force)
docker rm -f mycontainer
```

### State Monitoring Commands
```bash
# List all containers (running and stopped)
docker ps -a

# Show only running containers
docker ps

# Inspect container details
docker inspect <container>

# View container logs
docker logs <container>

# Monitor container resource usage
docker stats <container>

# Execute command in running container
docker exec -it <container> /bin/bash
```

### Pause/Unpause Operations
```bash
# Pause all processes in container
docker pause mycontainer

# Resume paused container
docker unpause mycontainer

# Check if container is paused
docker ps -f status=paused
```

## Lifecycle Management Best Practices

### 1. Graceful Shutdowns
- Always use `docker stop` instead of `docker kill` when possible
- Implement proper signal handling in your applications
- Set appropriate stop timeout values

```bash
# Stop with custom timeout (default is 10 seconds)
docker stop -t 30 mycontainer
```

### 2. Container Health Monitoring
```dockerfile
# Add health check to Dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
```

### 3. Resource Management
```bash
# Run with resource limits
docker run -m 512m --cpus="1.5" nginx

# Monitor resource usage
docker stats --no-stream
```

### 4. Clean Up Strategies
```bash
# Remove stopped containers
docker container prune

# Remove containers older than 24 hours
docker container prune --filter "until=24h"

# Remove all containers (dangerous!)
docker rm -f $(docker ps -aq)
```

## Common Lifecycle Scenarios

### Development Workflow
1. **Create** container for testing
2. **Start** container to run application
3. **Stop** container when done testing
4. **Start** again for further testing
5. **Delete** when no longer needed

### Production Deployment
1. **Create** and **Run** container
2. Monitor container health
3. **Pause** for maintenance (optional)
4. **Stop** for updates
5. **Delete** old version after successful deployment

### Debugging Workflow
1. **Pause** problematic container
2. Create debug container with shared volumes
3. **Unpause** original container
4. Analyze and fix issues
5. **Stop** and **Delete** debug container

## Exit Codes Reference

| Exit Code | Meaning |
|-----------|---------|
| 0 | Success |
| 1 | General application error |
| 125 | Docker daemon error |
| 126 | Container command not executable |
| 127 | Container command not found |
| 128+n | Fatal error signal "n" |

## Troubleshooting Common Issues

### Container Won't Start
```bash
# Check container logs
docker logs <container>

# Inspect container configuration
docker inspect <container>

# Check system resources
docker system df
```

### Container Exits Immediately
```bash
# Run interactively to debug
docker run -it <image> /bin/bash

# Check entry point and command
docker inspect <image> | grep -E "(Entrypoint|Cmd)"
```

### Cannot Remove Container
```bash
# Force remove running container
docker rm -f <container>

# Check for dependent containers
docker ps -a --filter ancestor=<image>
```

## Advanced Topics

### Container Orchestration
- **Docker Compose**: Manages multi-container applications
- **Docker Swarm**: Native Docker clustering
- **Kubernetes**: Advanced container orchestration platform

### Container Persistence
- **Volumes**: Persist data beyond container lifecycle
- **Bind Mounts**: Mount host directories
- **tmpfs Mounts**: In-memory storage

### Security Considerations
- Run containers with non-root users
- Use minimal base images
- Regularly update base images
- Implement proper secret management

## Conclusion

Understanding the Docker container lifecycle is essential for:
- Efficient resource management
- Proper application deployment
- Effective debugging and troubleshooting
- Container orchestration strategies

By following the lifecycle stages and best practices outlined in this guide, you can ensure reliable and efficient Docker container management in your development and production environments.