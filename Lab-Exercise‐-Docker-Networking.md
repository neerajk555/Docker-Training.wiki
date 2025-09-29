**A Comprehensive Step-by-Step Guide to Docker Networking**

## Learning Objectives
By the end of this lab, you will:
- Understand Docker's default networking behavior
- Create and manage custom Docker networks
- Configure container communication across different networks
- Implement port mapping and exposure
- Troubleshoot common networking issues

## Prerequisites
- Docker installed and running
- Basic understanding of Docker containers
- Command line familiarity

## Lab Environment Setup
Before we start, let's ensure Docker is running and clean up any existing containers:

```cmd
docker --version
docker system prune -f
```

---

## Part 1: Understanding Default Docker Networks

### Step 1: Explore Default Networks
Docker comes with three default networks. Let's examine them:

```cmd
docker network ls
```

**Expected Output:**
```
NETWORK ID     NAME      DRIVER    SCOPE
xxxxxxxxxxxx   bridge    bridge    local
xxxxxxxxxxxx   host      host      local
xxxxxxxxxxxx   none      null      local
```

### Step 2: Inspect the Default Bridge Network
```cmd
docker network inspect bridge
```

**Question:** What IP range is assigned to the default bridge network?

### Step 3: Create Your First Networked Container
```cmd
docker run -d --name web1 nginx:alpine
docker inspect web1 | findstr "IPAddress"
```

### Step 4: Test Default Network Connectivity
```cmd
docker run -it --name test1 alpine sh
```

Inside the container, try:
```sh
# Test connectivity to web1 container
ping web1
# This should fail - default bridge doesn't provide name resolution

# Exit the container
exit
```

Clean up:
```cmd
docker rm -f web1 test1
```

---

## Part 2: Custom Bridge Networks

### Step 5: Create a Custom Bridge Network
```cmd
docker network create --driver bridge my-network
docker network ls
docker network inspect my-network
```

### Step 6: Run Containers on Custom Network
```cmd
docker run -d --name web1 --network my-network nginx:alpine
docker run -d --name web2 --network my-network nginx:alpine
```

### Step 7: Test Name Resolution in Custom Network
```cmd
docker run -it --name test-container --network my-network alpine sh
```

Inside the container:
```sh
# Test name resolution (this should work now!)
ping web1
ping web2
nslookup web1
exit
```

### Step 8: Verify Network Configuration
```cmd
docker network inspect my-network
```

**Question:** How many containers are connected to `my-network`?

---

## Part 3: Port Mapping and External Access

### Step 9: Port Mapping Basics
```cmd
# Remove existing containers
docker rm -f web1 web2 test-container

# Run nginx with port mapping
docker run -d --name web-server -p 8080:80 --network my-network nginx:alpine
```

### Step 10: Test External Access
Open your browser and go to `http://localhost:8080`

Or use curl:
```cmd
curl http://localhost:8080
```

### Step 11: Multiple Port Mappings
```cmd
docker run -d --name multi-port ^
  -p 8081:80 ^
  -p 9090:8080 ^
  --network my-network ^
  nginx:alpine
```

---

## Part 4: Inter-Container Communication

### Step 12: Create a Multi-Container Application
Let's create a simple web application with a database:

```cmd
# Create a database container
docker run -d --name mysql-db ^
  --network my-network ^
  -e MYSQL_ROOT_PASSWORD=rootpass ^
  -e MYSQL_DATABASE=testdb ^
  mysql:8.0

# Create a web application that connects to the database
docker run -d --name webapp ^
  --network my-network ^
  -p 8082:80 ^
  -e DATABASE_HOST=mysql-db ^
  nginx:alpine
```

### Step 13: Test Inter-Container Communication
```cmd
# Connect to webapp container
docker exec -it webapp sh
```

Inside the webapp container:
```sh
# Test connectivity to database
ping mysql-db
nslookup mysql-db
# Try to connect to MySQL (if mysql client is available)
# telnet mysql-db 3306
exit
```

---

## Part 5: Multiple Networks and Container Connectivity

### Step 14: Create Multiple Networks
```cmd
docker network create frontend-network
docker network create backend-network
```

### Step 15: Multi-Network Container Setup
```cmd
# Remove previous containers
docker rm -f webapp mysql-db web-server multi-port

# Create backend database
docker run -d --name database ^
  --network backend-network ^
  -e MYSQL_ROOT_PASSWORD=secret ^
  -e MYSQL_DATABASE=appdb ^
  mysql:8.0

# Create application server connected to both networks
docker run -d --name app-server ^
  --network frontend-network ^
  nginx:alpine

# Connect app-server to backend network as well
docker network connect backend-network app-server

# Create frontend web server
docker run -d --name frontend ^
  --network frontend-network ^
  -p 8083:80 ^
  nginx:alpine
```

### Step 16: Verify Multi-Network Connectivity
```cmd
# Check app-server's network connections
docker exec -it app-server sh
```

Inside app-server:
```sh
# Should be able to reach both frontend and database
ping frontend
ping database
exit
```

---

## Part 6: Host and None Networks

### Step 17: Using Host Network
```cmd
# Run container with host network (no network isolation)
docker run -d --name host-container --network host nginx:alpine
```

**Note:** In host mode, the container uses the host's network directly.

### Step 18: Using None Network (No Networking)
```cmd
# Run container with no network
docker run -it --name isolated --network none alpine sh
```

Inside the container:
```sh
# This container has no network interfaces except loopback
ip addr show
ping 8.8.8.8  # This should fail
exit
```

---

## Part 7: Docker Compose Networking

### Step 19: Create a Docker Compose File
Create a file named `docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8084:80"
    networks:
      - frontend
    depends_on:
      - api

  api:
    image: nginx:alpine
    networks:
      - frontend
      - backend
    depends_on:
      - db

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: password123
      MYSQL_DATABASE: myapp
    networks:
      - backend

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
```

### Step 20: Launch Multi-Container Application
```cmd
docker-compose up -d
docker-compose ps
```

### Step 21: Test Compose Network
```cmd
docker-compose exec api sh
```

Inside the api container:
```sh
# Test connectivity
ping web
ping db
nslookup db
exit
```

---

## Part 8: Network Troubleshooting

### Step 22: Common Network Debugging Commands
```cmd
# List all networks
docker network ls

# Inspect specific network
docker network inspect frontend

# See which containers are on a network
docker network inspect backend --format='{{range .Containers}}{{.Name}} {{end}}'

# Check container's network settings
docker exec api ip addr show

# Check routing table
docker exec api ip route

# Check DNS resolution
docker exec api nslookup db
```

### Step 23: Network Connectivity Testing
```cmd
# Test port connectivity
docker exec api nc -zv db 3306

# Test HTTP connectivity
docker exec api wget -qO- http://web

# Check network statistics
docker exec api netstat -tuln
```

---

## Part 9: Network Security and Isolation

### Step 24: Create Isolated Networks
```cmd
# Create isolated networks for different environments
docker network create --internal dev-network
docker network create --internal prod-network
```

### Step 25: Test Network Isolation
```cmd
# Create containers in different isolated networks
docker run -d --name dev-app --network dev-network alpine sleep 3600
docker run -d --name prod-app --network prod-network alpine sleep 3600

# Test that they cannot communicate
docker exec dev-app ping prod-app  # This should fail
```

---

## Part 10: Cleanup and Best Practices

### Step 26: Cleanup Resources
```cmd
# Stop and remove all containers
docker-compose down
docker container prune -f

# Remove custom networks
docker network rm my-network frontend-network backend-network dev-network prod-network

# Verify cleanup
docker network ls
docker container ls -a
```

### Step 27: Network Best Practices Review

**Key Best Practices:**
1. **Use custom networks** instead of default bridge for better name resolution
2. **Implement network segmentation** for security
3. **Use specific port mappings** rather than exposing all ports
4. **Name your networks meaningfully** for easier management
5. **Use docker-compose** for multi-container applications
6. **Monitor network performance** in production environments

---

## Summary and Key Takeaways

### What You've Learned:
- ✅ Default Docker networks (bridge, host, none)
- ✅ Creating and managing custom bridge networks
- ✅ Container name resolution and communication
- ✅ Port mapping and external access
- ✅ Multi-network container configurations
- ✅ Docker Compose networking
- ✅ Network troubleshooting techniques
- ✅ Security and network isolation

### Next Steps:
1. Practice with overlay networks for Docker Swarm
2. Explore network plugins for advanced scenarios
3. Learn about load balancing with Docker networks
4. Study production networking patterns

---

## Quick Reference Commands

```cmd
# Network Management
docker network ls                              # List networks
docker network create <network-name>          # Create network
docker network rm <network-name>              # Remove network
docker network inspect <network-name>         # Inspect network
docker network connect <network> <container>  # Connect container to network
docker network disconnect <network> <container> # Disconnect container

# Container Networking
docker run --network <network-name> <image>   # Run on specific network
docker run -p <host-port>:<container-port>    # Port mapping
docker exec <container> ip addr show          # Show IP configuration
docker exec <container> ping <target>         # Test connectivity
```

**Congratulations! You've completed the Docker Networking Lab Exercise.**