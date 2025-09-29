## Overview
This lab will teach you the fundamentals of Docker volumes and how to implement them for persistent data storage. You'll learn about different volume types and practice common volume operations.

## Learning Objectives
By the end of this lab, you will be able to:
- Understand what Docker volumes are and why they're important
- Create and manage Docker volumes
- Mount volumes to containers
- Share data between containers using volumes
- Use bind mounts vs named volumes
- Inspect and clean up volumes

## Prerequisites
- Docker installed on your system
- Basic understanding of Docker containers
- Command line familiarity

## What are Docker Volumes?

Docker volumes are the preferred mechanism for persisting data generated and used by Docker containers. Unlike the container's filesystem, volumes:
- Persist data beyond the container's lifecycle
- Can be shared between multiple containers
- Are managed by Docker
- Work across different operating systems

## Lab Exercises

### Exercise 1: Understanding the Problem - Data Loss in Containers

**Step 1.1:** Create a container and add some data
```bash
docker run -it --name temp-container ubuntu:latest
```

**Step 1.2:** Inside the container, create a file
```bash
echo "This is important data!" > /tmp/important.txt
cat /tmp/important.txt
exit
```

**Step 1.3:** Stop and remove the container
```bash
docker stop temp-container
docker rm temp-container
```

**Step 1.4:** Try to run the container again
```bash
docker run -it --name temp-container ubuntu:latest
cat /tmp/important.txt
```

**Result:** The file is gone! This demonstrates why we need volumes for persistent storage.

### Exercise 2: Creating and Using Named Volumes

**Step 2.1:** Create a named volume
```bash
docker volume create my-data-volume
```

**Step 2.2:** List all volumes
```bash
docker volume ls
```

**Step 2.3:** Inspect the volume
```bash
docker volume inspect my-data-volume
```

**Step 2.4:** Run a container with the volume mounted
```bash
docker run -it --name volume-container -v my-data-volume:/app/data ubuntu:latest
```

**Step 2.5:** Create data in the mounted volume
```bash
cd /app/data
echo "This data will persist!" > persistent-file.txt
echo "Container ID: $(hostname)" >> persistent-file.txt
cat persistent-file.txt
exit
```

**Step 2.6:** Remove the container and create a new one with the same volume
```bash
docker rm volume-container
docker run -it --name new-container -v my-data-volume:/app/data ubuntu:latest
```

**Step 2.7:** Check if data persists
```bash
cat /app/data/persistent-file.txt
exit
```

**Result:** The data persists across container restarts!

### Exercise 3: Using Bind Mounts

**Step 3.1:** Create a directory on your host system
```bash
# On Windows (cmd)
mkdir C:\docker-data

# On Windows (PowerShell)
New-Item -ItemType Directory -Path "C:\docker-data"
```

**Step 3.2:** Create a file in the host directory
```bash
# On Windows (cmd)
echo "Data from host system" > C:\docker-data\host-file.txt

# On Windows (PowerShell)
"Data from host system" | Out-File -FilePath "C:\docker-data\host-file.txt"
```

**Step 3.3:** Run a container with bind mount
```bash
# On Windows
docker run -it --name bind-container -v C:\docker-data:/container/data ubuntu:latest
```

**Step 3.4:** Check the mounted data and add more
```bash
ls /container/data
cat /container/data/host-file.txt
echo "Data added from container" >> /container/data/host-file.txt
echo "New file from container" > /container/data/container-file.txt
exit
```

**Step 3.5:** Check the host directory
```bash
# On Windows (cmd)
dir C:\docker-data
type C:\docker-data\host-file.txt
type C:\docker-data\container-file.txt
```

**Result:** Changes are immediately reflected on both host and container!

### Exercise 4: Sharing Volumes Between Multiple Containers

**Step 4.1:** Create a shared volume
```bash
docker volume create shared-volume
```

**Step 4.2:** Start first container (producer)
```bash
docker run -d --name producer -v shared-volume:/shared alpine:latest sh -c "while true; do echo 'Data from producer at $(date)' >> /shared/log.txt; sleep 5; done"
```

**Step 4.3:** Start second container (consumer)
```bash
docker run -it --name consumer -v shared-volume:/shared alpine:latest
```

**Step 4.4:** Monitor the shared data
```bash
tail -f /shared/log.txt
# Press Ctrl+C to stop monitoring
exit
```

**Step 4.5:** Clean up
```bash
docker stop producer consumer
docker rm producer consumer
```

### Exercise 5: Volume Management and Cleanup

**Step 5.1:** List all volumes
```bash
docker volume ls
```

**Step 5.2:** See detailed information about volumes
```bash
docker volume inspect my-data-volume
docker volume inspect shared-volume
```

**Step 5.3:** Create containers to see volume usage
```bash
docker run -d --name test1 -v my-data-volume:/data alpine:latest sleep 3600
docker run -d --name test2 -v shared-volume:/data alpine:latest sleep 3600
```

**Step 5.4:** Try to remove a volume in use
```bash
docker volume rm my-data-volume
```
**Note:** This should fail because the volume is in use.

**Step 5.5:** Stop and remove containers
```bash
docker stop test1 test2
docker rm test1 test2
```

**Step 5.6:** Now remove volumes
```bash
docker volume rm my-data-volume shared-volume
```

**Step 5.7:** Remove unused volumes (cleanup)
```bash
docker volume prune
```

### Exercise 6: Practical Example - Web Server with Persistent Logs

**Step 6.1:** Create a volume for web server logs
```bash
docker volume create web-logs
```

**Step 6.2:** Run nginx with volume mounted
```bash
docker run -d --name web-server -p 8080:80 -v web-logs:/var/log/nginx nginx:latest
```

**Step 6.3:** Generate some web traffic
```bash
# Open browser to http://localhost:8080 or use curl
curl http://localhost:8080
curl http://localhost:8080/nonexistent-page
```

**Step 6.4:** Check logs in another container
```bash
docker run --rm -v web-logs:/logs alpine:latest ls -la /logs
docker run --rm -v web-logs:/logs alpine:latest cat /logs/access.log
```

**Step 6.5:** Restart web server and check logs persist
```bash
docker stop web-server
docker rm web-server
docker run -d --name web-server-new -p 8080:80 -v web-logs:/var/log/nginx nginx:latest
```

**Step 6.6:** Verify logs are still there
```bash
docker run --rm -v web-logs:/logs alpine:latest cat /logs/access.log
```

**Step 6.7:** Cleanup
```bash
docker stop web-server-new
docker rm web-server-new
docker volume rm web-logs
```

## Key Concepts Summary

### Volume Types
1. **Named Volumes**: Managed by Docker, portable across environments
2. **Bind Mounts**: Direct mapping to host filesystem
3. **tmpfs Mounts**: Stored in host memory (not covered in this lab)

### Volume Commands Reference
```bash
# Volume management
docker volume create <volume-name>
docker volume ls
docker volume inspect <volume-name>
docker volume rm <volume-name>
docker volume prune  # Remove unused volumes

# Using volumes with containers
docker run -v <volume-name>:<container-path> <image>
docker run -v <host-path>:<container-path> <image>

# Multiple volumes
docker run -v vol1:/path1 -v vol2:/path2 <image>
```

### Best Practices
1. Use named volumes for data that needs to persist
2. Use bind mounts for development when you need host access
3. Always specify mount points clearly
4. Regularly clean up unused volumes
5. Use volumes for databases, logs, and configuration files

## Troubleshooting

### Common Issues
1. **Permission Problems**: Ensure proper file permissions on bind mounts
2. **Path Issues**: Use absolute paths for bind mounts
3. **Volume Not Found**: Check if volume exists with `docker volume ls`
4. **Data Not Persisting**: Verify correct mount point syntax

### Verification Commands
```bash
# Check if volume is mounted correctly
docker inspect <container-name> | grep -A 10 "Mounts"

# Check volume usage
docker system df -v

# See which containers use a volume
docker ps -a --filter volume=<volume-name>
```

## Quiz Questions
1. What happens to data stored in a container's filesystem when the container is removed?
2. What's the difference between a named volume and a bind mount?
3. Can multiple containers share the same volume simultaneously?
4. How do you remove all unused volumes at once?

## Next Steps
- Explore Docker Compose with volumes
- Learn about volume drivers for network storage
- Study backup and restore strategies for volumes
- Practice with database containers and persistent storage

## Conclusion
Docker volumes are essential for any application that needs persistent data storage. By completing this lab, you've learned how to create, manage, and use volumes effectively in your Docker workflows.