# Docker Compose Lab Exercise: Multi-Container Application

## Objective
Learn how to use Docker Compose to orchestrate a multi-container application consisting of a Python web application and a PostgreSQL database running on Ubuntu-based images.

---

## What is Docker Compose?

Docker Compose is a tool that allows you to define and run multiple Docker containers as a single application. Instead of manually starting each container with lengthy `docker run` commands, you define all your services in a `docker-compose.yml` file and manage them together.

**Key Benefits:**
- Run multiple containers with a single command
- Define all services, networks, and volumes in one file
- Easy to manage dependencies between services
- Great for development and testing environments

---

## Prerequisites

Before starting this exercise, ensure you have:
1. **Docker installed** on your system (includes Docker Compose)
2. **Basic understanding** of Docker containers and images
3. **A text editor** (VS Code, Notepad, etc.)
4. **Command line access** (PowerShell, CMD, or Bash)

To verify Docker Compose is installed, run:
```bash
docker-compose --version
```

---

## Exercise Overview

We'll build a multi-container application with:
- **Web Service**: A Python Flask application (on Ubuntu 20.04)
- **Database Service**: PostgreSQL database (on Ubuntu 20.04)
- **Network**: Custom network for inter-container communication
- **Volumes**: Persistent data storage for the database

---

## Step 1: Create Project Directory Structure

First, create a folder for your project and organize the necessary files.

### What to do:
1. Create a new folder called `docker-compose-app`
2. Inside it, create these subdirectories:
   - `app/` - for Python application files
   - `postgres/` - for database initialization scripts

### Why?
Organizing your files keeps the project clean and makes it easier to manage application code, configuration files, and database scripts separately.

**Commands:**
```bash
mkdir docker-compose-app
cd docker-compose-app
mkdir app postgres
```

---

## Step 2: Create the Python Web Application

Create a simple Flask web application that connects to the PostgreSQL database.

### What to do:
Create a file `app/app.py` with the following content:

```python
from flask import Flask, jsonify
import psycopg2
from psycopg2 import sql
import os
from datetime import datetime

app = Flask(__name__)

# Database connection parameters from environment variables
DB_HOST = os.getenv('DB_HOST', 'db')
DB_NAME = os.getenv('DB_NAME', 'myappdb')
DB_USER = os.getenv('DB_USER', 'myuser')
DB_PASSWORD = os.getenv('DB_PASSWORD', 'mypassword')
DB_PORT = os.getenv('DB_PORT', '5432')

def get_db_connection():
    """
    Creates and returns a connection to the PostgreSQL database.
    This function handles connection retry logic.
    """
    try:
        conn = psycopg2.connect(
            host=DB_HOST,
            database=DB_NAME,
            user=DB_USER,
            password=DB_PASSWORD,
            port=DB_PORT
        )
        return conn
    except Exception as e:
        print(f"Database connection error: {e}")
        return None

@app.route('/')
def home():
    """
    Home endpoint that returns a welcome message.
    """
    return jsonify({
        "message": "Welcome to Docker Compose Lab!",
        "status": "success",
        "timestamp": datetime.now().isoformat()
    })

@app.route('/health')
def health():
    """
    Health check endpoint. Verifies both the app and database are running.
    """
    conn = get_db_connection()
    
    if conn is None:
        return jsonify({
            "status": "Database connection failed",
            "app_running": True,
            "database_running": False
        }), 500
    
    try:
        cur = conn.cursor()
        cur.execute('SELECT 1')
        cur.close()
        conn.close()
        
        return jsonify({
            "status": "All systems operational",
            "app_running": True,
            "database_running": True
        }), 200
    except Exception as e:
        return jsonify({
            "status": f"Error: {str(e)}",
            "app_running": True,
            "database_running": False
        }), 500

@app.route('/create-table')
def create_table():
    """
    Creates a sample table in the database.
    """
    conn = get_db_connection()
    if conn is None:
        return jsonify({"error": "Database connection failed"}), 500
    
    try:
        cur = conn.cursor()
        cur.execute('''
            CREATE TABLE IF NOT EXISTS users (
                id SERIAL PRIMARY KEY,
                name VARCHAR(100),
                email VARCHAR(100),
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        ''')
        conn.commit()
        cur.close()
        conn.close()
        
        return jsonify({
            "message": "Table 'users' created successfully",
            "status": "success"
        })
    except Exception as e:
        return jsonify({"error": str(e)}), 500

@app.route('/add-user/<name>/<email>')
def add_user(name, email):
    """
    Adds a new user to the database.
    """
    conn = get_db_connection()
    if conn is None:
        return jsonify({"error": "Database connection failed"}), 500
    
    try:
        cur = conn.cursor()
        cur.execute(
            'INSERT INTO users (name, email) VALUES (%s, %s) RETURNING id',
            (name, email)
        )
        user_id = cur.fetchone()[0]
        conn.commit()
        cur.close()
        conn.close()
        
        return jsonify({
            "message": f"User '{name}' added successfully",
            "user_id": user_id,
            "status": "success"
        })
    except Exception as e:
        return jsonify({"error": str(e)}), 500

@app.route('/list-users')
def list_users():
    """
    Retrieves all users from the database.
    """
    conn = get_db_connection()
    if conn is None:
        return jsonify({"error": "Database connection failed"}), 500
    
    try:
        cur = conn.cursor()
        cur.execute('SELECT id, name, email, created_at FROM users')
        users = cur.fetchall()
        cur.close()
        conn.close()
        
        user_list = [
            {
                "id": user[0],
                "name": user[1],
                "email": user[2],
                "created_at": user[3].isoformat() if user[3] else None
            }
            for user in users
        ]
        
        return jsonify({
            "users": user_list,
            "count": len(user_list),
            "status": "success"
        })
    except Exception as e:
        return jsonify({"error": str(e)}), 500

if __name__ == '__main__':
    # Run the Flask app on all interfaces (0.0.0.0) so it's accessible from outside the container
    app.run(host='0.0.0.0', port=5000, debug=True)
```

### Explanation of Key Parts:

- **Environment Variables**: The app reads database credentials from environment variables, which we'll define in the compose file
- **Database Connection**: The `get_db_connection()` function establishes connections to PostgreSQL
- **Endpoints**: Various routes that demonstrate database operations (create table, add users, list users, health checks)
- **Error Handling**: Gracefully handles database connection failures

---

## Step 3: Create a Requirements File

Create a `app/requirements.txt` file that lists all Python dependencies:

```
Flask==2.3.0
psycopg2-binary==2.9.6
```

### Why?
The `requirements.txt` file tells Docker which Python packages need to be installed in the container. This is standard practice in Python projects.

---

## Step 4: Create a Dockerfile for the Python App

Create a `app/Dockerfile` to define how the Python application image is built:

```dockerfile
# Use Ubuntu 20.04 as the base image
FROM ubuntu:20.04

# Set environment variables
ENV DEBIAN_FRONTEND=noninteractive
ENV PYTHONUNBUFFERED=1

# Install system dependencies required for Python and database connectivity
RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    postgresql-client \
    && rm -rf /var/lib/apt/lists/*

# Set the working directory inside the container
WORKDIR /app

# Copy the requirements.txt file into the container
COPY requirements.txt .

# Install Python dependencies using pip
RUN pip3 install --no-cache-dir -r requirements.txt

# Copy the Flask application into the container
COPY app.py .

# Expose port 5000 (the port Flask runs on)
EXPOSE 5000

# Run the application when the container starts
CMD ["python3", "app.py"]
```

### Explanation of Each Line:

| Line | Explanation |
|------|-------------|
| `FROM ubuntu:20.04` | Use Ubuntu 20.04 as the base image - this is the OS the container runs on |
| `ENV DEBIAN_FRONTEND=noninteractive` | Prevents interactive prompts during package installation |
| `ENV PYTHONUNBUFFERED=1` | Ensures Python output is sent directly to logs (important for debugging) |
| `apt-get update && apt-get install` | Updates package lists and installs Python, pip, and PostgreSQL client tools |
| `WORKDIR /app` | Creates and sets `/app` as the working directory (where commands execute) |
| `COPY requirements.txt .` | Copies requirements.txt from your computer into the container |
| `RUN pip3 install` | Installs Python packages listed in requirements.txt |
| `COPY app.py .` | Copies the Flask application into the container |
| `EXPOSE 5000` | Documents that the app listens on port 5000 (doesn't actually open the port) |
| `CMD ["python3", "app.py"]` | The command to run when the container starts |

---

## Step 5: Create a Database Initialization Script

Create a `postgres/init.sql` file to initialize the database with a sample table:

```sql
-- Create the database (if it doesn't exist)
CREATE DATABASE IF NOT EXISTS myappdb;

-- Switch to the new database
\c myappdb;

-- Create the users table
CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert some sample data
INSERT INTO users (name, email) VALUES 
    ('Alice Johnson', 'alice@example.com'),
    ('Bob Smith', 'bob@example.com'),
    ('Charlie Brown', 'charlie@example.com')
ON CONFLICT (email) DO NOTHING;

-- Create a logs table for auditing
CREATE TABLE IF NOT EXISTS logs (
    id SERIAL PRIMARY KEY,
    action VARCHAR(255),
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Log the database initialization
INSERT INTO logs (action) VALUES ('Database initialized');
```

### Why This File?
When PostgreSQL container starts, this script automatically runs, creating tables and sample data. This demonstrates how to persist and manage database schemas.

---

## Step 6: Create the Docker Compose File

Create a `docker-compose.yml` file in the root of your project. This is the **most important file** for managing both containers:

```yaml
version: '3.8'

# Define the services (containers) that make up the application
services:
  
  # Web service - Python Flask application
  web:
    # Build the Docker image from the Dockerfile in the app directory
    build:
      context: ./app
      dockerfile: Dockerfile
    
    # Container name for easy reference
    container_name: python-web-app
    
    # Ports mapping: expose port 5000 from container to port 5000 on host machine
    ports:
      - "5000:5000"
    
    # Environment variables passed to the Flask application
    environment:
      DB_HOST: db
      DB_NAME: myappdb
      DB_USER: myuser
      DB_PASSWORD: mypassword
      DB_PORT: 5432
      FLASK_ENV: development
    
    # Depends on the 'db' service - ensures database starts first
    depends_on:
      - db
    
    # Connect to a custom network (defined at the bottom)
    networks:
      - app-network
    
    # Restart policy: always restart if container stops
    restart: unless-stopped
    
    # Volume mount for code synchronization (for development)
    volumes:
      - ./app:/app
  
  # Database service - PostgreSQL
  db:
    # Use the official PostgreSQL image on Ubuntu 20.04
    image: ubuntu:20.04
    
    # Container name for easy reference
    container_name: postgres-database
    
    # Environment variables for PostgreSQL
    environment:
      POSTGRES_DB: myappdb
      POSTGRES_USER: myuser
      POSTGRES_PASSWORD: mypassword
    
    # Expose port 5432 (PostgreSQL default port) - only accessible from other containers
    ports:
      - "5432:5432"
    
    # Mount the initialization script so it runs on startup
    volumes:
      - ./postgres/init.sql:/docker-entrypoint-initdb.d/init.sql
      - postgres_data:/var/lib/postgresql/data
    
    # Connect to the same custom network
    networks:
      - app-network
    
    # Restart policy
    restart: unless-stopped
    
    # Healthcheck to verify database is ready
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "myuser"]
      interval: 10s
      timeout: 5s
      retries: 5

# Define named volumes for persistent data storage
volumes:
  postgres_data:
    driver: local

# Define a custom network for service-to-service communication
networks:
  app-network:
    driver: bridge
```

### Detailed Explanation of Docker Compose File:

#### **Version and Basic Structure**
```yaml
version: '3.8'
```
- Specifies the Docker Compose file format version
- Version 3.8 is the latest stable version with good feature support

#### **Web Service Configuration**

| Property | Purpose |
|----------|---------|
| `build` | Tells Docker to build an image from the Dockerfile in `./app` directory |
| `container_name` | Human-readable name for the container |
| `ports` | Maps port 5000 on the host to port 5000 in the container (format: `host:container`) |
| `environment` | Sets environment variables inside the container (database credentials, etc.) |
| `depends_on` | Ensures the `db` service starts before the `web` service |
| `networks` | Connects the service to the custom `app-network` |
| `restart` | `unless-stopped` means the container restarts automatically if it crashes |
| `volumes` | Mounts the local `./app` folder into the container for live code reloading |

#### **Database Service Configuration**

| Property | Purpose |
|----------|---------|
| `image` | Uses the official PostgreSQL image (installs PostgreSQL automatically) |
| `environment` | PostgreSQL-specific environment variables for database setup |
| `ports` | Port mapping for database access (usually only from other containers) |
| `volumes` | Two important mounts: 1) initialization script, 2) persistent data storage |
| `healthcheck` | Regularly checks if PostgreSQL is ready; useful for `depends_on` |

#### **Volumes Section**
```yaml
volumes:
  postgres_data:
    driver: local
```
- `postgres_data` is a **named volume** that persists database data
- Even if the container stops, data is preserved in this volume
- The volume is stored on your host machine in a Docker-managed directory

#### **Networks Section**
```yaml
networks:
  app-network:
    driver: bridge
```
- Creates a custom bridge network
- Allows services to communicate by service name (e.g., `db` service is accessible at hostname `db`)
- More secure and organized than the default network

---

## Step 7: Project Directory Structure

Before running, your project should look like this:

```
docker-compose-app/
│
├── docker-compose.yml          # Main Docker Compose configuration file
│
├── app/
│   ├── Dockerfile              # Instructions to build the Python app image
│   ├── app.py                  # Python Flask application
│   ├── requirements.txt         # Python dependencies
│   └── __pycache__/           # (Auto-generated, ignore)
│
└── postgres/
    └── init.sql                # Database initialization script
```

---

## Step 8: Build and Start the Application

### Build the Images
```bash
docker-compose build
```

**What happens:**
- Docker reads the `docker-compose.yml` file
- It builds the Python application image using the Dockerfile
- It downloads the PostgreSQL image
- Images are stored locally on your computer for reuse

### Start the Services
```bash
docker-compose up -d
```

**Explanation of `-d` flag:**
- `-d` means "detached mode" - runs containers in the background
- Without it, you'd see all logs in your terminal and need to stop with Ctrl+C

### View Running Containers
```bash
docker-compose ps
```

**You should see output like:**
```
NAME                     COMMAND                  SERVICE   STATUS
postgres-database        "postgres"               db        Up 2 minutes
python-web-app          "python3 app.py"         web       Up 1 minute
```

---

## Step 9: Test the Application

### Test the Home Endpoint
```bash
curl http://localhost:5000/
```

**Expected response:**
```json
{
  "message": "Welcome to Docker Compose Lab!",
  "status": "success",
  "timestamp": "2024-01-15T10:30:45.123456"
}
```

### Check System Health
```bash
curl http://localhost:5000/health
```

**Expected response:**
```json
{
  "status": "All systems operational",
  "app_running": true,
  "database_running": true
}
```

### Create Database Table
```bash
curl http://localhost:5000/create-table
```

### Add a User
```bash
curl http://localhost:5000/add-user/John%20Doe/john@example.com
```

### List All Users
```bash
curl http://localhost:5000/list-users
```

---

## Step 10: View Logs

### View All Logs
```bash
docker-compose logs
```

### View Logs from Specific Service
```bash
docker-compose logs web
docker-compose logs db
```

### Follow Logs in Real-Time
```bash
docker-compose logs -f web
```

---

## Step 11: Connect to the Database Container

### Access PostgreSQL CLI from Outside
```bash
docker exec -it postgres-database psql -U myuser -d myappdb
```

Once inside the PostgreSQL prompt, you can run SQL commands:
```sql
SELECT * FROM users;
SELECT * FROM logs;
\dt  -- List all tables
\q   -- Quit
```

### Access the Web Container
```bash
docker exec -it python-web-app bash
```

This opens a bash terminal inside the Python container.

---

## Step 12: Stop and Clean Up

### Stop All Containers
```bash
docker-compose stop
```

The containers stop but aren't deleted; data in volumes is preserved.

### Stop and Remove Containers
```bash
docker-compose down
```

Containers are removed, but volumes (database data) persist.

### Complete Cleanup (Removes Everything)
```bash
docker-compose down -v
```

**Warning:** The `-v` flag removes volumes too, so you'll lose database data!

---

## Key Concepts Summary

### 1. **Services**
- Independent containers that work together
- In our case: web app and database
- Can scale horizontally (run multiple instances)

### 2. **Networks**
- Allow containers to communicate by hostname
- The web app refers to the database as `db`, not an IP address
- More flexible than hardcoding IP addresses

### 3. **Volumes**
- Provide persistent storage for data
- Database data survives container restarts
- Can be mounted from host machine or named volumes

### 4. **Environment Variables**
- Configuration passed to containers at runtime
- Database credentials, API keys, etc.
- Keep sensitive info out of code

### 5. **Depends On**
- Defines startup order
- Ensures database is available before web app tries to connect

---

## Common Issues and Troubleshooting

### Issue: "Cannot connect to database"
**Solution:**
1. Check if containers are running: `docker-compose ps`
2. View logs: `docker-compose logs db`
3. Verify service name matches in environment variables (should be `db`)

### Issue: "Port 5000 is already in use"
**Solution:**
Change the port mapping in `docker-compose.yml`:
```yaml
ports:
  - "5001:5000"  # Access on 5001 instead
```

### Issue: "Database not initializing"
**Solution:**
1. Delete the volume: `docker-compose down -v`
2. Rebuild: `docker-compose build --no-cache`
3. Restart: `docker-compose up -d`

### Issue: "Connection refused" even though services are running
**Solution:**
Wait a few seconds - PostgreSQL takes time to start. Check healthcheck:
```bash
docker-compose ps
```
Wait until the `db` service shows "healthy".

---

## Practice Exercises

### Exercise 1: Add a Products Table
Modify `postgres/init.sql` to add a products table with columns: id, name, price, created_at.

### Exercise 2: Extend the Flask App
Add endpoints in `app.py` to:
- Get a product by ID: `/product/<id>`
- List all products: `/products`
- Add a product: `/add-product/<name>/<price>`

### Exercise 3: Environment Configuration
Create a `.env` file with database credentials and modify `docker-compose.yml` to use it:
```env
DB_USER=newuser
DB_PASSWORD=newpassword
```

### Exercise 4: Multiple Replicas
Modify `docker-compose.yml` to run 3 instances of the web service using profiles or by defining multiple web services.

---

## Advanced Concepts

### Use a Dockerfile for PostgreSQL
Instead of using the default image, create `postgres/Dockerfile` to customize the database image.

### Health Checks
The web service can also have a healthcheck:
```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
  interval: 30s
  timeout: 10s
  retries: 3
```

### Override with docker-compose.override.yml
Create a separate override file for development-specific settings without modifying the main compose file.

### Environment Variables Management
Use a `.env` file for development and separate files for production:
```bash
docker-compose --env-file production.env up
```

---

## Conclusion

You've learned:
- ✅ What Docker Compose is and why it's useful
- ✅ How to structure a multi-container project
- ✅ Creating Dockerfiles for custom images
- ✅ Defining services with docker-compose.yml
- ✅ Configuring networking and volumes
- ✅ Managing multiple containers with single commands
- ✅ Debugging and troubleshooting containers

Docker Compose is essential for local development and simple production deployments. As you grow, explore **Kubernetes** for more complex orchestration needs.

Happy containerizing! 🚀
