## Table of Contents
1. [Introduction](#introduction)
2. [Why Docker Networking?](#why-docker-networking)
3. [Network Types](#network-types)
4. [Default Networks](#default-networks)
5. [Advanced Networking](#advanced-networking)
6. [Practical Examples](#practical-examples)
7. [Best Practices](#best-practices)
8. [Troubleshooting](#troubleshooting)

---

## Introduction

**Docker Networking** is a feature that allows containers to communicate with each other and with the host machine. It's a fundamental aspect of Docker that enables you to build scalable, distributed applications using containers.

Think of Docker networking like creating a virtual network where containers are like computers, and they need ways to communicate with each other. Without networking, containers would be completely isolated and unable to share data or services.

### Key Concept
- **Containers are isolated by default**, but Docker provides mechanisms to connect them
- **Multiple containers can run services** and need to communicate with each other
- **Networking is handled at the OS level** using Linux network namespaces

---

## Why Docker Networking?

### Real-World Scenarios

1. **Web Application Stack**
   - A web server container needs to talk to a database container
   - A frontend container needs to communicate with a backend API container
   ```
   Browser → Nginx Container → Node.js Container → PostgreSQL Container
   ```

2. **Microservices Architecture**
   - Multiple services running in separate containers need to communicate
   - Service discovery becomes important

3. **Testing and Development**
   - Test containers need to connect to database containers
   - Development services need to interact with each other

### Benefits of Docker Networking
- **Container Isolation**: Containers are isolated but can communicate when needed
- **Service Discovery**: Containers can find each other by name
- **Port Mapping**: Expose container ports to the host or other containers
- **Security**: Control which containers can talk to each other
- **Flexibility**: Create different network topologies for different use cases

---

## Network Types

Docker provides several built-in network drivers for different use cases:

### 1. **Bridge Network** (Default)

**What is it?**
- The default network driver for containers
- Creates a virtual bridge that acts like a software switch
- Each container gets its own network interface
- Provides network isolation between containers

**Characteristics:**
- Containers can communicate via IP address or hostname
- Good for single-host deployments
- Containers can map ports to the host machine
- Automatic DNS resolution between containers

**When to use:**
- Single-host applications
- Development and testing
- Simple multi-container applications

**Example:**
```bash
# Create a bridge network
docker network create my-bridge

# Run a container on the bridge
docker run -d --name db --network my-bridge mysql:latest

# Another container on the same bridge can reach it by hostname
docker run -d --name web --network my-bridge nginx
```

### 2. **Host Network**

**What is it?**
- Container shares the host's network stack
- No network isolation between container and host
- Container uses the host's IP address and ports directly

**Characteristics:**
- **Highest performance** (no bridging overhead)
- Container ports map directly to host ports
- No custom DNS resolution
- Limited isolation (security consideration)

**When to use:**
- High-performance applications
- When you need direct access to host network
- Monitoring or logging agents

**Example:**
```bash
docker run -d --network host nginx
# Port 80 on the container = Port 80 on the host
```

**⚠️ Warning:** Host networking is **not available on Docker Desktop for Windows/Mac** - only on Linux.

### 3. **Overlay Network**

**What is it?**
- Used in Docker Swarm mode
- Enables communication between containers across multiple hosts
- Creates a distributed network

**Characteristics:**
- Multi-host networking capability
- Containers on different hosts can communicate
- Requires Docker Swarm or Kubernetes
- Uses encryption for security

**When to use:**
- Distributed applications across multiple machines
- Docker Swarm deployments
- High-availability setups

**Example:**
```bash
# Requires Swarm mode enabled
docker network create --driver overlay my-overlay-network
```

### 4. **None Network**

**What is it?**
- Container has no network access
- Complete network isolation

**Characteristics:**
- No external connectivity
- Only loopback interface available (localhost)
- Most isolated option

**When to use:**
- Containers that don't need networking
- Testing and debugging
- Security-sensitive workloads

**Example:**
```bash
docker run -d --network none nginx
```

### 5. **Macvlan Network**

**What is it?**
- Allows containers to appear as physical devices on the network
- Container gets its own MAC address
- Makes container appear like a real device on the host network

**Characteristics:**
- Direct connection to host network
- Each container has its own MAC address
- Can assign containers directly to host network segments

**When to use:**
- Legacy applications needing MAC addresses
- Direct connection to physical networks
- Special networking requirements

---

## Default Networks

When you install Docker, it automatically creates three default networks:

### Bridge (default)
```bash
docker network ls
# Output shows a "bridge" network
```

### Host
- Represents the host's network

### None
- For containers with no networking

---

## How Docker Networking Works

### Network Isolation Using Namespaces

Docker uses Linux **network namespaces** to isolate containers:

```
Host Machine
├── Host Network Namespace
│   └── eth0 (Host's network interface)
│
├── Container 1 Network Namespace
│   ├── eth0 (Container's interface)
│   └── Connected via Virtual Ethernet Pair
│
├── Container 2 Network Namespace
│   ├── eth0 (Container's interface)
│   └── Connected via Virtual Ethernet Pair
│
└── Bridge (Virtual Switch)
    └── Connects all containers
```

### DNS Resolution

Docker includes an **embedded DNS server** (127.0.0.11:53):

- Containers can reference each other by **container name**
- Docker automatically updates DNS records when containers start/stop
- Services in a Docker Network have a `*.service.docker` FQDN

**Example:**
```bash
# Container "web" can reach "database" by name (no IP needed)
docker exec web ping database
```

---

## Port Mapping vs Port Publishing

### Port Publishing (Mapping to Host)
```bash
docker run -p 8080:80 nginx
# -p host_port:container_port
# Host port 8080 → Container port 80
```

### Container-to-Container Communication
```bash
# No port mapping needed, internal communication uses container IP
docker run --network my-bridge -d --name db mysql
docker run --network my-bridge -d --name web nginx
# web can reach db on port 3306 without mapping
```

---

## Advanced Networking

### Container Linking (Legacy - Not Recommended)
```bash
docker run -d --name db mysql
docker run -d --link db:database nginx
# Deprecated - use networks instead
```

### Custom Bridge Networks

**Why create custom bridge networks?**
- Better isolation than default bridge
- Built-in DNS resolution
- More control over container communication
- Can have multiple containers on multiple networks

**Create and manage:**
```bash
# Create network
docker network create my-app-network

# Run containers on network
docker run -d --name backend --network my-app-network node-app
docker run -d --name frontend --network my-app-network nginx

# Connect existing container to network
docker network connect my-app-network my-container

# Disconnect
docker network disconnect my-app-network my-container

# Inspect network
docker network inspect my-app-network
```

### Environment Variables for Networking
```bash
docker run -d \
  --name web \
  -e DB_HOST=database \
  -e DB_PORT=5432 \
  my-app
```

---

## Practical Examples

### Example 1: Simple Web Application with Database

```bash
# Step 1: Create a custom bridge network
docker network create myapp-network

# Step 2: Run PostgreSQL database
docker run -d \
  --name postgres-db \
  --network myapp-network \
  -e POSTGRES_PASSWORD=secret \
  postgres:13

# Step 3: Run Node.js web application
docker run -d \
  --name node-app \
  --network myapp-network \
  -p 3000:3000 \
  -e DATABASE_URL=postgresql://postgres:secret@postgres-db:5432/mydb \
  my-node-app

# Step 4: Test connectivity
docker exec node-app ping postgres-db
# PING postgres-db (172.18.0.2): 56 data bytes
```

### Example 2: Docker Compose (Recommended)

Using Docker Compose automatically handles networking:

```yaml
version: '3.8'

services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
    networks:
      - app-network

  db:
    image: postgres:13
    environment:
      POSTGRES_PASSWORD: secret
    networks:
      - app-network

  backend:
    image: node:16
    environment:
      DATABASE_URL: postgresql://postgres:secret@db:5432/mydb
    networks:
      - app-network

networks:
  app-network:
    driver: bridge
```

**Run it:**
```bash
docker-compose up -d
# All containers are automatically networked!
```

### Example 3: Exposing Services to Host Machine

```bash
# Container port 5000 → Host port 8080
docker run -d \
  --name api \
  -p 8080:5000 \
  my-api-app

# Access from host: http://localhost:8080
# Access from other containers: http://api:5000
```

### Example 4: Multi-Network Setup

```bash
# Create two separate networks
docker network create frontend-network
docker network create backend-network

# Frontend container
docker run -d --name nginx --network frontend-network nginx

# Backend database
docker run -d --name db --network backend-network postgres

# Application server connected to both networks
docker run -d \
  --name app \
  --network frontend-network \
  --network backend-network \
  my-app

# Now app can talk to both nginx and db
```

---

## Network Inspection and Debugging

### View All Networks
```bash
docker network ls
# List all networks
```

### Inspect a Network
```bash
docker network inspect myapp-network
# Shows connected containers, gateway, subnet, etc.
```

### Check Container Network Settings
```bash
docker inspect my-container | grep -A 10 "NetworkSettings"
# Shows IP address, networks, ports
```

### Test Connectivity
```bash
# Ping another container
docker exec my-container ping other-container

# Check if service is reachable
docker exec my-container curl http://other-container:8080

# Use nslookup to test DNS
docker exec my-container nslookup other-container
```

### Check Network Ports
```bash
docker port my-container
# Shows port mappings
```

---

## Best Practices

### 1. Use Custom Bridge Networks
```bash
# ✅ GOOD
docker network create myapp
docker run --network myapp myimage

# ❌ AVOID
docker run --link other-container myimage  # Deprecated
```

### 2. Use Container Names Instead of IPs
```bash
# ✅ GOOD
docker exec app ping database
# Automatic DNS resolution

# ❌ AVOID
docker exec app ping 172.18.0.2
# Hardcoded IP - breaks if container restarts
```

### 3. Use Docker Compose for Multi-Container Apps
```yaml
# ✅ GOOD - Networking handled automatically
version: '3.8'
services:
  web: ...
  db: ...
```

### 4. Secure Your Networks
```bash
# Don't expose unnecessary ports
docker run -p 5432:5432 postgres  # ❌ Database exposed!
docker run postgres               # ✅ Only internal access

# Use firewalls and network policies
# Implement least privilege access
```

### 5. Plan Your Network Architecture
```
Before running containers, design:
- Which containers need to communicate?
- Do they need external access?
- Security boundaries?
- Performance requirements?
```

### 6. Use Environment Variables
```bash
# ✅ GOOD
docker run -e DB_HOST=database myapp

# ❌ AVOID
# Hardcoding database address in application
```

### 7. Document Your Network Setup
```bash
# Create named networks for clarity
docker network create production-db-network
docker network create production-api-network

# Helps team understand your architecture
```

---

## Troubleshooting Common Issues

### Issue 1: Containers Can't Reach Each Other

**Problem:**
```bash
docker exec web ping db
# ping: db: Name or service not known
```

**Solutions:**
```bash
# 1. Check if both containers are on the same network
docker network inspect bridge

# 2. Containers must be on a custom bridge or overlay network
docker network create mynet
docker run --network mynet myimage

# 3. Check container is running
docker ps  # Verify container is listed
```

### Issue 2: Port Already in Use

**Problem:**
```bash
docker run -p 8080:80 nginx
# Error: bind: address already in use
```

**Solutions:**
```bash
# 1. Use a different host port
docker run -p 8081:80 nginx

# 2. Find and stop the process using port 8080
netstat -ano | findstr :8080  # Windows
lsof -i :8080                 # Linux/Mac

# 3. Remove the container using that port
docker rm container-id
```

### Issue 3: Can't Connect to Service from Host

**Problem:**
```bash
# Container running on port 80, but localhost:80 doesn't work
```

**Solutions:**
```bash
# 1. Must publish port with -p flag
docker run -p 80:80 nginx

# 2. Use correct host IP (not container IP)
# On Windows/Mac: use localhost or 127.0.0.1
# On Linux: use 0.0.0.0 or actual IP

# 3. Check if firewall is blocking
# Windows Defender Firewall might block ports
```

### Issue 4: DNS Resolution Not Working

**Problem:**
```bash
docker exec app nslookup database
# server can't find database
```

**Solutions:**
```bash
# 1. Ensure containers on same custom network
docker network create app-net
docker run --network app-net database

# 2. Check DNS server is running
docker exec app cat /etc/resolv.conf

# 3. Verify container name matches hostname
docker ps  # Check exact container name

# 4. Use --link in legacy bridge (not recommended)
```

### Issue 5: Network Performance Issues

**Problem:**
Container-to-container communication is slow

**Solutions:**
```bash
# 1. Use host network if possible (Linux only)
docker run --network host myapp

# 2. Check for network congestion
docker stats  # Monitor resource usage

# 3. Use overlay networks for multi-host
# Better performance than bridge for multiple hosts

# 4. Implement connection pooling in application
```

---

## Summary

Docker networking is essential for:
- ✅ Container communication
- ✅ Service discovery
- ✅ Port management
- ✅ Application isolation and security
- ✅ Building distributed systems

**Key Takeaways:**
1. **Bridge networks** are best for most use cases
2. **Use container names**, not IP addresses
3. **Docker Compose** simplifies networking
4. **Custom networks** provide better isolation
5. **Test connectivity** with `docker exec` and `ping`/`curl`

Start simple, use Docker Compose, and scale up as your needs grow!

