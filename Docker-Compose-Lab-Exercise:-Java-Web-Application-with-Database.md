## Objective
Learn Docker Compose by building a complete Java Spring Boot application with MySQL database, including advanced features like volumes, health checks, and container networking.

---

## What We're Building

A professional 3-container setup:
1. **Java Web App** - Spring Boot REST API
2. **MySQL Database** - Persistent data storage
3. **phpMyAdmin** - Database management UI (optional bonus)

**Bonus Advanced Features:**
- Health checks (verify containers are healthy)
- Volumes (save database data permanently)
- Networks (containers talk to each other)
- Environment variables (configuration management)

---

## Prerequisites

You need:
1. **Docker installed** with Docker Compose
2. **A text editor** (VS Code, Notepad, etc.)
3. **Command line** (CMD, PowerShell, or Terminal)
4. **Java JDK 11+** (for local testing, optional)

**Verify:**
```bash
docker --version
docker-compose --version
```

---

# PART 1: BEGINNER BASICS

## Step 1: Create Project Structure

Create a folder with the proper organization:

```bash
mkdir java-docker-app
cd java-docker-app
mkdir src/main/java/com/example
mkdir src/main/resources
```

---

## Step 2: Create a Simple Java Spring Boot App

Create file: `src/main/java/com/example/Application.java`

```java
package com.example;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import java.util.HashMap;
import java.util.Map;

@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

@RestController
class HelloController {
    
    @GetMapping("/")
    public Map<String, String> hello() {
        Map<String, String> response = new HashMap<>();
        response.put("message", "Hello from Java Docker!");
        response.put("status", "running");
        return response;
    }
    
    @GetMapping("/health")
    public Map<String, String> health() {
        Map<String, String> response = new HashMap<>();
        response.put("status", "healthy");
        response.put("app", "Java Spring Boot");
        response.put("version", "1.0");
        return response;
    }
}
```

**What it does:**
- `@SpringBootApplication` - Marks this as a Spring Boot app
- `@RestController` - Makes it a web API
- `@GetMapping` - Creates REST endpoints
- `/` - Home endpoint (returns JSON)
- `/health` - Health check endpoint

---

## Step 3: Create Properties File

Create: `src/main/resources/application.properties`

```properties
# Server Configuration
server.port=8080

# Database Configuration
spring.datasource.url=jdbc:mysql://db:3306/javadb
spring.datasource.username=javauser
spring.datasource.password=javapassword
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA/Hibernate Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
```

**Key points:**
- `spring.datasource.url=jdbc:mysql://db:3306/javadb` - Connects to database container named "db"
- Port `8080` - Standard Java application port
- Credentials match what we'll set in Docker Compose

---

## Step 4: Create Maven POM File

Create: `pom.xml` (in root folder)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>java-docker-app</artifactId>
    <version>1.0.0</version>

    <name>Java Docker App</name>
    <description>Spring Boot with Docker Compose</description>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.7.0</version>
        <relativePath/>
    </parent>

    <dependencies>
        <!-- Spring Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Spring Data JPA -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <!-- MySQL Connector -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>8.0.33</version>
        </dependency>

        <!-- Lombok (for cleaner code) -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

**Dependencies included:**
- `spring-boot-starter-web` - REST API support
- `spring-boot-starter-data-jpa` - Database ORM
- `mysql-connector-java` - MySQL driver
- `lombok` - Cleaner code

---

## Step 5: Create Dockerfile for Java App

Create: `Dockerfile` (in root folder)

```dockerfile
# Stage 1: Build the application
FROM maven:3.8-openjdk-11 AS builder

WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Run the application
FROM openjdk:11-jre-slim

WORKDIR /app

# Copy JAR from builder stage
COPY --from=builder /app/target/*.jar app.jar

# Expose port 8080 (Java app port)
EXPOSE 8080

# Run the application
CMD ["java", "-jar", "app.jar"]
```

**Multi-stage build explanation:**
1. **Builder stage**: Uses maven:3.8 to compile code and create JAR
   - More dependencies, larger image
   - Used only for building
2. **Runtime stage**: Uses openjdk:11-jre-slim (smaller)
   - Only includes JRE (runtime), not development tools
   - Final image is much smaller
   - Copies compiled JAR from builder

**Benefits:**
- Final image: ~200MB (instead of ~600MB)
- Faster deployment
- Less security risk (no build tools in production)

---

## Step 6: Create Docker Compose File (Basic)

Create: `docker-compose.yml` (in root folder)

```yaml
version: '3.8'

services:
  
  # Java Web Application
  app:
    build: .
    container_name: java-app
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/javadb
      SPRING_DATASOURCE_USERNAME: javauser
      SPRING_DATASOURCE_PASSWORD: javapassword
    depends_on:
      db:
        condition: service_healthy
    networks:
      - app-network
    restart: unless-stopped
  
  # MySQL Database
  db:
    image: mysql:8.0
    container_name: mysql-db
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: javadb
      MYSQL_USER: javauser
      MYSQL_PASSWORD: javapassword
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - app-network
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  mysql-data:
    driver: local

networks:
  app-network:
    driver: bridge
```

### Key Components Explained:

**App Service (Java):**
- `build: .` - Build from Dockerfile in current folder
- `ports: "8080:8080"` - Access app at localhost:8080
- `environment:` - Pass database config to app
- `depends_on:` - Wait for db to be healthy before starting
- `networks:` - Connect to app-network
- `restart: unless-stopped` - Auto-restart if crashes

**Database Service (MySQL):**
- `image: mysql:8.0` - Use official MySQL image
- `environment:` - Set MySQL credentials
- `volumes: mysql-data:/var/lib/mysql` - Save data permanently
- `healthcheck:` - Check if MySQL is ready (advanced!)
- `networks:` - Connect to app-network

**Volumes Section:**
```yaml
volumes:
  mysql-data:
```
- Creates a named volume
- Stores database files outside containers
- Data survives container restarts/removal

**Networks Section:**
```yaml
networks:
  app-network:
```
- Custom bridge network
- Allows app to connect to db using hostname `db`
- More secure than default network

---

## Step 7: Project Structure

Your folder should look like:

```
java-docker-app/
├── docker-compose.yml       ← Run containers
├── Dockerfile              ← Build Java app
├── pom.xml                 ← Maven configuration
└── src/
    └── main/
        ├── java/
        │   └── com/example/
        │       └── Application.java
        └── resources/
            └── application.properties
```

---

## Step 8: Build and Run

Open terminal in your project folder:

```bash
# Build and start containers
docker-compose up -d

# Check status
docker-compose ps
```

**Expected output:**
```
NAME              SERVICE   STATUS           PORTS
java-app          app       Up 2 minutes     0.0.0.0:8080->8080/tcp
mysql-db          db        Up 2 minutes     0.0.0.0:3306->3306/tcp
```

---

## Step 9: Test Your Application

### Test the API
```bash
# Home endpoint
curl http://localhost:8080/
```

**Response:**
```json
{
  "message": "Hello from Java Docker!",
  "status": "running"
}
```

### Health Check
```bash
curl http://localhost:8080/health
```

**Response:**
```json
{
  "status": "healthy",
  "app": "Java Spring Boot",
  "version": "1.0"
}
```

---

## Step 10: View Logs

```bash
# All logs
docker-compose logs

# Java app logs only
docker-compose logs app

# Follow in real-time
docker-compose logs -f app
```

---

## Step 11: Stop and Cleanup

```bash
# Stop containers
docker-compose stop

# Stop and remove containers (keeps data)
docker-compose down

# Stop and remove everything (deletes data!)
docker-compose down -v
```

---

# PART 2: ADVANCED FEATURES

Now let's enhance the Docker Compose file with professional features!

---

## Advanced Feature 1: Database Initialization Script

Create: `init.sql` (in root folder)

```sql
-- Create tables
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS posts (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    title VARCHAR(255) NOT NULL,
    content TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Insert sample data
INSERT INTO users (name, email) VALUES
    ('Alice Johnson', 'alice@example.com'),
    ('Bob Smith', 'bob@example.com'),
    ('Charlie Brown', 'charlie@example.com')
ON DUPLICATE KEY UPDATE id=id;

-- Create index for performance
CREATE INDEX idx_user_email ON users(email);
CREATE INDEX idx_post_user ON posts(user_id);
```

---

## Advanced Feature 2: Enhanced Docker Compose with Advanced Features

Replace your `docker-compose.yml` with:

```yaml
version: '3.8'

services:
  
  # Java Spring Boot Application
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: java-app
    
    # Ports: external:internal
    ports:
      - "8080:8080"
    
    # Environment variables
    environment:
      # Database connection
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/javadb?allowPublicKeyRetrieval=true&useSSL=false
      SPRING_DATASOURCE_USERNAME: javauser
      SPRING_DATASOURCE_PASSWORD: javapassword
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
      
      # Application settings
      SERVER_SERVLET_CONTEXT_PATH: /api
      JAVA_OPTS: "-Xmx512m -Xms256m"
    
    # Wait for database to be healthy
    depends_on:
      db:
        condition: service_healthy
    
    # Volume for application logs
    volumes:
      - app-logs:/app/logs
      - ./src:/app/src  # Development mode (reload code changes)
    
    # Network connection
    networks:
      - app-network
    
    # Auto-restart policy
    restart: unless-stopped
    
    # Resource limits (advanced!)
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M
    
    # Health check for the application
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
  
  
  # MySQL Database
  db:
    image: mysql:8.0
    container_name: mysql-db
    
    # Environment variables for MySQL
    environment:
      # Root user password
      MYSQL_ROOT_PASSWORD: rootpassword
      
      # Create database and user
      MYSQL_DATABASE: javadb
      MYSQL_USER: javauser
      MYSQL_PASSWORD: javapassword
      
      # MySQL options (advanced!)
      MYSQL_INITDB_SKIP_TZINFO: 1
    
    # Ports: external:internal
    ports:
      - "3306:3306"
    
    # Persistent data volume
    volumes:
      # Named volume for database files
      - mysql-data:/var/lib/mysql
      
      # SQL init script (runs on first start)
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
      
      # Custom MySQL configuration
      - ./my.cnf:/etc/mysql/conf.d/custom.cnf
    
    # Network connection
    networks:
      - app-network
    
    # Auto-restart policy
    restart: unless-stopped
    
    # Health check for database
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "javauser", "-pjavapassword"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 20s
    
    # Resource limits (advanced!)
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M
  

  # PhpMyAdmin - Database GUI (Optional)
  phpmyadmin:
    image: phpmyadmin:5.2
    container_name: phpmyadmin
    
    # Environment variables
    environment:
      PMA_HOST: db
      PMA_USER: javauser
      PMA_PASSWORD: javapassword
      PMA_DATABASE: javadb
    
    # Ports
    ports:
      - "8081:80"
    
    # Network connection
    networks:
      - app-network
    
    # Wait for database
    depends_on:
      - db
    
    # Restart policy
    restart: unless-stopped


# Define named volumes
volumes:
  mysql-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: ./mysql-data
  
  app-logs:
    driver: local


# Define networks
networks:
  app-network:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
```

### Advanced Features Explained:

#### **1. Health Checks**
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
  interval: 30s        # Check every 30 seconds
  timeout: 10s         # Wait max 10 seconds for response
  retries: 3           # Fail after 3 failed checks
  start_period: 40s    # Grace period before first check
```
- Verifies container is working
- `depends_on` with `service_healthy` waits for this

#### **2. Resource Limits**
```yaml
deploy:
  resources:
    limits:
      cpus: '1'        # Max 1 CPU core
      memory: 1G       # Max 1GB RAM
    reservations:
      cpus: '0.5'      # Reserve 0.5 CPU
      memory: 512M     # Reserve 512MB RAM
```
- Prevents containers from consuming all system resources
- Essential for production

#### **3. Multiple Volumes**
```yaml
volumes:
  - mysql-data:/var/lib/mysql          # Database files
  - ./init.sql:/docker-entrypoint-initdb.d/init.sql  # Init script
  - ./my.cnf:/etc/mysql/conf.d/custom.cnf  # Config file
```
- Different volumes for different purposes
- Some are named (persistent), some are bind mounts (local)

#### **4. PhpMyAdmin Container**
- Web UI to manage MySQL
- Access at http://localhost:8081
- Depends on database being ready

---

## Advanced Feature 3: Custom MySQL Configuration

Create: `my.cnf` (in root folder)

```ini
[mysqld]
# Connection and performance settings
max_connections=100
wait_timeout=28800

# Character set
character-set-server=utf8mb4
collation-server=utf8mb4_unicode_ci

# InnoDB settings
default-storage-engine=InnoDB
innodb_buffer_pool_size=256M
innodb_log_file_size=100M

# Logging
log_error=/var/log/mysql/error.log
log_bin=/var/log/mysql/mysql-bin.log
binlog_format=row

[client]
default-character-set=utf8mb4
```

---

## Advanced Feature 4: Enhanced Java Entity

Update: `src/main/java/com/example/Application.java`

```java
package com.example;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;
import org.springframework.data.jpa.repository.JpaRepository;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import javax.persistence.*;
import java.util.HashMap;
import java.util.Map;
import java.util.List;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

// ============ DATABASE ENTITY ============
@Entity
@Table(name = "users")
@Data
@NoArgsConstructor
@AllArgsConstructor
class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String name;
    
    @Column(unique = true, nullable = false)
    private String email;
}

// ============ REPOSITORY ============
interface UserRepository extends JpaRepository<User, Long> {
    List<User> findByName(String name);
}

// ============ REST CONTROLLER ============
@RestController
@RequestMapping("/api")
class UserController {
    
    private final UserRepository userRepository;
    
    public UserController(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
    
    @GetMapping("/")
    public Map<String, String> home() {
        Map<String, String> response = new HashMap<>();
        response.put("message", "Java Docker Compose App");
        response.put("version", "1.0");
        return response;
    }
    
    @GetMapping("/health")
    public Map<String, Object> health() {
        Map<String, Object> response = new HashMap<>();
        response.put("status", "healthy");
        response.put("app", "Java Spring Boot");
        response.put("users_count", userRepository.count());
        return response;
    }
    
    @GetMapping("/users")
    public List<User> getUsers() {
        return userRepository.findAll();
    }
    
    @GetMapping("/users/{id}")
    public User getUser(@PathVariable Long id) {
        return userRepository.findById(id).orElse(null);
    }
    
    @PostMapping("/users")
    public User createUser(@RequestBody User user) {
        return userRepository.save(user);
    }
    
    @DeleteMapping("/users/{id}")
    public void deleteUser(@PathVariable Long id) {
        userRepository.deleteById(id);
    }
}
```

---

## Advanced Feature 5: Docker Compose Override File

Create: `docker-compose.override.yml` (for development)

```yaml
# This file overrides docker-compose.yml for development
# It's automatically used when you run docker-compose up

version: '3.8'

services:
  app:
    # Build with verbose output
    build:
      context: .
      dockerfile: Dockerfile
      args:
        - MAVEN_OPTS=-X
    
    # Expose debug port
    ports:
      - "8080:8080"
      - "5005:5005"  # Java debug port
    
    # More verbose environment
    environment:
      JAVA_OPTS: "-Xmx512m -Xms256m -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005"
    
    # Watch for code changes (development)
    volumes:
      - ./src:/app/src
      - app-logs:/app/logs

  db:
    # Development database settings
    environment:
      MYSQL_LOG_CONSOLE: 1
```

---

## Step 12: Running with Advanced Features

### Build and Start Everything

```bash
# Build images and start all containers
docker-compose up -d

# Check all services
docker-compose ps

# View logs with follow
docker-compose logs -f
```

### Access Your Services

| Service | URL | Purpose |
|---------|-----|---------|
| Java App | http://localhost:8080 | Main API |
| PhpMyAdmin | http://localhost:8081 | Database UI |
| MySQL | localhost:3306 | Direct DB access |

---

## Step 13: Advanced Commands

### Scale Services (Run multiple instances)
```bash
# Run 3 instances of app service
docker-compose up -d --scale app=3
```

### View Resource Usage
```bash
docker stats
```

### Execute Commands Inside Containers
```bash
# MySQL CLI
docker-compose exec db mysql -u javauser -p javapassword javadb

# Java container bash
docker-compose exec app bash
```

### Update Only One Service
```bash
# Rebuild just the app
docker-compose up -d --build app
```

### Check Service Dependencies
```bash
docker-compose config
```

---

## Step 14: Advanced Troubleshooting

### Check Container Logs
```bash
# Last 50 lines
docker-compose logs --tail=50 app

# Follow MySQL logs
docker-compose logs -f db
```

### Verify Health Status
```bash
# Shows health status
docker-compose ps
```

### Inspect Container
```bash
# See complete container details
docker inspect mysql-db

# See network info
docker network inspect java-docker-app_app-network
```

---

## Step 15: Production Deployment

For production, create: `docker-compose.prod.yml`

```yaml
version: '3.8'

services:
  app:
    build: .
    restart: always
    environment:
      JAVA_OPTS: "-Xmx1g -Xms512m"
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
  
  db:
    restart: always
    deploy:
      resources:
        limits:
          cpus: '1'
          memory: 2G
    environment:
      MYSQL_ROOT_PASSWORD_FILE: /run/secrets/db_root_password
    secrets:
      - db_root_password

secrets:
  db_root_password:
    file: ./secrets/db_root_password.txt
```

**Run production:**
```bash
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

---

## Key Concepts Summary

| Concept | Purpose |
|---------|---------|
| **Services** | Individual containers (app, database, etc.) |
| **Ports** | Map container ports to host ports |
| **Volumes** | Persistent storage outside containers |
| **Networks** | Allow containers to communicate |
| **Health Checks** | Verify container is working properly |
| **Depends On** | Control startup order |
| **Environment Variables** | Configuration management |
| **Resource Limits** | Prevent resource exhaustion |
| **Multi-stage Build** | Smaller, faster images |
| **Override File** | Different configs for dev/prod |

---

## Complete File Structure

```
java-docker-app/
├── docker-compose.yml          ← Main config (production)
├── docker-compose.override.yml ← Development overrides
├── docker-compose.prod.yml     ← Production specific
├── Dockerfile                  ← Build Java app
├── pom.xml                     ← Maven config
├── init.sql                    ← Database init script
├── my.cnf                      ← MySQL config
├── mysql-data/                 ← Database storage (auto-created)
└── src/
    └── main/
        ├── java/
        │   └── com/example/
        │       └── Application.java
        └── resources/
            └── application.properties
```

---

## Troubleshooting Guide

### Problem: "Port 8080 already in use"
```yaml
# Change in docker-compose.yml
ports:
  - "9000:8080"  # Access on 9000
```

### Problem: "Cannot connect to database"
```bash
# Wait for database to be healthy
docker-compose logs db

# Ensure proper credentials match
docker-compose exec db mysql -u javauser -p
```

### Problem: "Out of memory"
```yaml
# Increase limits in docker-compose.yml
deploy:
  resources:
    limits:
      memory: 2G
```

### Problem: "Application won't start"
```bash
# Check Java logs
docker-compose logs app

# Verify database connectivity
docker-compose exec app curl http://db:3306
```

---

## Next Steps & Practice

1. **Add authentication** - Add Spring Security
2. **Add caching** - Add Redis service
3. **Add monitoring** - Add Prometheus & Grafana
4. **Add message queue** - Add RabbitMQ service
5. **Add search** - Add Elasticsearch
6. **Implement CI/CD** - Use GitHub Actions with Docker

---

## Quick Reference

```bash
# Essential commands
docker-compose up -d                    # Start all
docker-compose ps                       # Status
docker-compose logs -f                  # Watch logs
docker-compose stop                     # Stop
docker-compose down                     # Remove
docker-compose exec app bash            # Enter container
docker-compose build                    # Rebuild images

# Advanced commands
docker-compose config                   # Validate config
docker-compose restart app              # Restart one service
docker-compose up -d --build app        # Rebuild & restart one
docker stats                            # Resource usage
docker-compose events                   # Watch events
```

---

## Conclusion

You've learned:
✅ Basic Docker Compose setup with Java  
✅ Multi-container orchestration  
✅ Database configuration and initialization  
✅ Health checks and container dependencies  
✅ Volumes for persistent storage  
✅ Networks for inter-container communication  
✅ Resource limits and deployment best practices  
✅ Advanced features (PhpMyAdmin, overrides, production setup)  
✅ Professional debugging and troubleshooting  

**You're now ready to deploy enterprise Java applications with Docker Compose!** 🚀
