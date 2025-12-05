## Objective
Learn how to create a Dockerfile using Ubuntu as the base image to run a basic Python Flask web application. This exercise emphasizes building from a minimal OS image and explicitly installing Python.

---

## What You'll Learn
- Using Ubuntu as a base image instead of language-specific images
- Installing Python and dependencies from scratch on Ubuntu
- Building a simple Flask web application
- Mapping ports and accessing web services in containers
- Understanding the differences between using OS images vs. language-specific images

---

## Prerequisites
- Docker installed on your system ([Install Docker](https://docs.docker.com/get-docker/))
- Basic Python and web development knowledge
- Understanding of HTTP and web servers
- A text editor (VS Code, Notepad, etc.)
- Terminal/Command Prompt access

---

## Why Use Ubuntu Instead of Official Python Image?

### Comparison: Ubuntu vs. Official Python Image

| Aspect | Ubuntu Base | Official Python |
|--------|-------------|-----------------|
| **Starting Point** | Minimal OS | Pre-configured Python |
| **Learning Value** | Learn system setup | Focus on application |
| **Image Size** | ~77MB (base) | ~150MB (slim), ~1GB (full) |
| **Control** | Maximum customization | Less control |
| **Real-world Use** | Common in enterprises | Better for microservices |
| **Complexity** | More steps required | Quick to get started |

**When to use Ubuntu:**
- ✅ You need specific system packages
- ✅ Running multiple services in one container (not recommended, but sometimes needed)
- ✅ Learning infrastructure and system administration
- ✅ Legacy application requirements

**When to use Official Python Image:**
- ✅ Python-only applications
- ✅ Production microservices
- ✅ Minimal images are important
- ✅ Quick development cycle

---

## Part 1: Create Your Flask Web Application

### Step 1: Create Project Directory

```bash
mkdir python-web-app
cd python-web-app
```

**Explanation**: Create a dedicated directory to organize all your application files and Dockerfile.

---

### Step 2: Create a Flask Application

Create a file named `app.py`:

```python
from flask import Flask, jsonify
from datetime import datetime

# Create Flask application instance
app = Flask(__name__)

# Define a simple route
@app.route('/')
def hello():
    return jsonify({
        'message': 'Hello from Docker Container!',
        'timestamp': datetime.now().isoformat(),
        'status': 'running'
    })

# Define an API endpoint
@app.route('/api/status')
def status():
    return jsonify({
        'status': 'online',
        'service': 'Python Flask Web App',
        'version': '1.0',
        'timestamp': datetime.now().isoformat()
    })

# Define a dynamic route
@app.route('/api/hello/<name>')
def greet(name):
    return jsonify({
        'message': f'Hello, {name}!',
        'timestamp': datetime.now().isoformat()
    })

# Health check endpoint (useful for monitoring)
@app.route('/health')
def health():
    return jsonify({'status': 'healthy'}), 200

if __name__ == '__main__':
    # Run the Flask development server
    # 0.0.0.0 means listen on all network interfaces
    # port 5000 is the default Flask port
    app.run(host='0.0.0.0', port=5000, debug=False)
```

**Explanation**:
- `from flask import Flask` - Imports the Flask framework
- `app = Flask(__name__)` - Creates a Flask application instance
- `@app.route('/')` - Decorator that maps the function to a URL route
- `host='0.0.0.0'` - Listen on all network interfaces (important for Docker!)
- `port=5000` - Listen on port 5000 (Flask default)

**Routes Defined:**
- `/` - Basic greeting endpoint
- `/api/status` - Returns application status
- `/api/hello/<name>` - Dynamic endpoint that accepts a name parameter
- `/health` - Health check endpoint for monitoring systems

---

### Step 3: Create Requirements File

Create a file named `requirements.txt`:

```
Flask==2.3.3
Werkzeug==2.3.7
```

**Explanation**:
- `Flask==2.3.3` - The web framework we're using
- `Werkzeug==2.3.7` - Flask's underlying WSGI utility library
- These packages will be installed when building the Docker image

**Note:** In production, you'd typically pin exact versions like this to ensure reproducibility.

---

## Part 2: Understanding Ubuntu and Dockerfile Instructions

### What is Ubuntu?

Ubuntu is a lightweight Linux distribution. When you use `ubuntu:22.04` as a base image:
- You get a minimal OS with package manager (`apt`)
- You need to install everything: Python, libraries, dependencies
- You have full control over what goes into the image

### New Instructions for Ubuntu-Based Dockerfile

| Instruction | Purpose | Example |
|---|---|---|
| **FROM** | Base image | `FROM ubuntu:22.04` |
| **RUN** | Execute commands | `RUN apt-get update` |
| **WORKDIR** | Set working directory | `WORKDIR /app` |
| **COPY** | Copy files | `COPY . /app` |
| **ENV** | Environment variables | `ENV PYTHONUNBUFFERED=1` |
| **EXPOSE** | Document ports | `EXPOSE 5000` |
| **CMD** | Default command | `CMD ["python3", "app.py"]` |

---

## Part 3: Build Your Dockerfile

### Step 4: Create the Dockerfile

Create a file named `Dockerfile` in your project directory:

```dockerfile
# Stage 1: Use Ubuntu 22.04 as the base image
FROM ubuntu:22.04

# Set working directory
WORKDIR /app

# Update package manager and install Python and pip
RUN apt-get update && \
    apt-get install -y python3 python3-pip && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Copy application files into container
COPY requirements.txt /app/
COPY app.py /app/

# Install Python dependencies
RUN pip3 install --no-cache-dir -r requirements.txt

# Set environment variable to prevent Python buffering
ENV PYTHONUNBUFFERED=1

# Expose port 5000
EXPOSE 5000

# Set the command to run the Flask app
CMD ["python3", "app.py"]
```

---

### Step 5: Detailed Explanation of Each Line

#### Line 1: `FROM ubuntu:22.04`
```dockerfile
FROM ubuntu:22.04
```

**What it does:**
- Specifies Ubuntu version 22.04 as the base image
- Ubuntu 22.04 is a stable, long-term support (LTS) release

**Why Ubuntu 22.04?**
- LTS versions receive security updates for 5 years
- Widely used in production environments
- Good balance between stability and modern packages

**Size Comparison:**
```
ubuntu:22.04    ~77MB
ubuntu:latest   ~77MB
python:3.11     ~150MB
python:3.11-slim ~120MB
```

**Important Note:** Ubuntu starts minimal - it has NO Python installed! That's why we need to install it ourselves.

---

#### Line 3: `WORKDIR /app`
```dockerfile
WORKDIR /app
```

**What it does:**
- Creates and sets `/app` as the working directory in the container
- All subsequent commands run from this directory
- It's like doing `mkdir /app && cd /app` in Linux

**Why it matters:**
- Organizes files in a predictable location
- Prevents file conflicts if multiple apps are in the container
- Makes paths in COPY and RUN commands clearer

**Example:**
```
WORKDIR /app
# From this point on, relative paths refer to /app
# COPY . . is equivalent to COPY . /app/
```

---

#### Line 5-8: `RUN apt-get update && ... && rm -rf`
```dockerfile
RUN apt-get update && \
    apt-get install -y python3 python3-pip && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

This is a critical instruction. Let's break it down completely:

##### `apt-get update`
```dockerfile
apt-get update
```
- Updates the package index (list of available packages)
- Like refreshing your app store before installing apps
- **Must be done before installing packages**

##### `apt-get install -y python3 python3-pip`
```dockerfile
apt-get install -y python3 python3-pip
```
- Installs two packages:
  - `python3` - The Python 3 interpreter
  - `python3-pip` - Python package manager (like npm for JavaScript)
- `-y` flag automatically answers "yes" to all prompts (non-interactive)

**Important for Docker:** Docker containers must run without user interaction, so `-y` is essential!

##### `apt-get clean`
```dockerfile
apt-get clean
```
- Removes the package cache to reduce image size
- Deletes `.deb` files that are no longer needed
- Saves ~100MB of space

##### `rm -rf /var/lib/apt/lists/*`
```dockerfile
rm -rf /var/lib/apt/lists/*
```
- Removes the package lists downloaded by `apt-get update`
- Further reduces image size
- These lists are not needed inside the container

**Combined Effect:**
```dockerfile
RUN apt-get update && \
    apt-get install -y python3 python3-pip && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

✅ **This is the Ubuntu equivalent of installing Python**
- Single RUN instruction with multiple commands (using `&&`)
- Cleans up after itself to minimize image size
- Best practice: combine related commands to reduce layers

**Alternative (NOT RECOMMENDED):**
```dockerfile
# ❌ This creates more layers and larger image
RUN apt-get update
RUN apt-get install -y python3 python3-pip
RUN apt-get clean
RUN rm -rf /var/lib/apt/lists/*
```

The `&&` operator chains commands - if any command fails, subsequent commands don't run.

---

#### Line 10-11: Copy Files
```dockerfile
COPY requirements.txt /app/
COPY app.py /app/
```

**What it does:**
- Copies files from your machine into the container
- `requirements.txt` goes to `/app/requirements.txt`
- `app.py` goes to `/app/app.py`

**Why two COPY commands?**
- Good Docker practice: copy `requirements.txt` first
- If only `app.py` changes, Docker reuses the cached `requirements.txt` layer
- Saves build time on code changes

**Alternative (less optimal):**
```dockerfile
# ❌ Less efficient - rebuilds requirements layer on any change
COPY . /app/
```

---

#### Line 14: `RUN pip3 install --no-cache-dir -r requirements.txt`
```dockerfile
RUN pip3 install --no-cache-dir -r requirements.txt
```

**What it does:**
- `pip3` - Python 3's package installer
- `install` - Installs packages
- `-r requirements.txt` - Reads packages from `requirements.txt` file
- `--no-cache-dir` - Doesn't save pip cache (saves space)

**Result:** Flask and Werkzeug are now installed in the container

**File Location:** Since we're in `/app` (from WORKDIR), pip installs packages to Python's site-packages directory.

---

#### Line 17: `ENV PYTHONUNBUFFERED=1`
```dockerfile
ENV PYTHONUNBUFFERED=1
```

**What it does:**
- Sets environment variable `PYTHONUNBUFFERED=1`
- Forces Python to output logs immediately instead of buffering

**Why Critical for Docker:**
- Without this, you might not see Flask startup messages in logs
- Buffering can hide errors and make debugging difficult
- This is a **best practice** for Python in Docker

**Effect:**
```
✅ WITH PYTHONUNBUFFERED=1:
   * Running on http://0.0.0.0:5000
   (Appears immediately)

❌ WITHOUT IT:
   * Running on http://0.0.0.0:5000
   (May appear much later or not at all)
```

---

#### Line 20: `EXPOSE 5000`
```dockerfile
EXPOSE 5000
```

**What it does:**
- Documents that the container listens on port 5000
- **Important:** Does NOT actually publish the port!
- Informational for image users

**Publishing vs. Exposing:**
```
EXPOSE 5000          ← Documentation only
docker run -p 8000:5000 image  ← Actually maps ports
```

The `-p 8000:5000` means:
- 8000 = port on your machine
- 5000 = port inside container

---

#### Line 23: `CMD ["python3", "app.py"]`
```dockerfile
CMD ["python3", "app.py"]
```

**What it does:**
- Sets the default command to run when container starts
- Equivalent to typing `python3 app.py` in terminal

**JSON Form (Recommended):**
```dockerfile
CMD ["python3", "app.py"]  # ✅ JSON form - preferred
```

**Shell Form (Discouraged):**
```dockerfile
CMD python3 app.py  # ⚠️ Shell form - less preferred
```

**Why JSON form is better:**
- Doesn't require a shell to run
- More predictable behavior
- Signals are handled correctly

---

## Part 4: Build the Docker Image

### Step 6: Build the Image

Navigate to your project directory and run:

```bash
docker build -t python-web-app:1.0 .
```

**Explanation:**
- `docker build` - Builds an image from Dockerfile
- `-t python-web-app:1.0` - Tags image with name and version
- `.` - Dockerfile is in current directory

**Expected Output:**
```
Sending build context to Docker daemon  3.072kB
Step 1/8 : FROM ubuntu:22.04
22.04: Pulling from library/ubuntu
a48441e9e75a: Pull complete
Digest: sha256:abc123...
Status: Downloaded newer image for ubuntu:22.04
 ---> abc123def456
Step 2/8 : WORKDIR /app
 ---> Running in abc123def456
 ---> def456ghi789
Step 3/8 : RUN apt-get update && apt-get install -y python3 python3-pip && ...
 ---> Running in def456ghi789
Reading package lists... Done
...
Setting up python3 (3.10.12-1~22.04) ...
...
 ---> ghi789jkl012
Step 4/8 : COPY requirements.txt /app/
 ---> jkl012mno345
Step 5/8 : COPY app.py /app/
 ---> mno345pqr678
Step 6/8 : RUN pip3 install --no-cache-dir -r requirements.txt
 ---> Running in pqr678stu901
Collecting Flask==2.3.3
...
Successfully installed Flask-2.3.3 Werkzeug-2.3.7
 ---> stu901vwx234
Step 7/8 : ENV PYTHONUNBUFFERED=1
 ---> vwx234yza567
Step 8/8 : CMD ["python3", "app.py"]
 ---> yza567bcd890
Successfully built yza567bcd890
Successfully tagged python-web-app:1.0
```

**What's happening:**
1. Docker pulls the Ubuntu 22.04 image
2. Executes each instruction in order
3. Creates a new layer for each instruction
4. Builds the final image

---

### Step 7: Verify the Image

```bash
docker images
```

**Output:**
```
REPOSITORY         TAG       IMAGE ID       CREATED        SIZE
python-web-app     1.0       yza567bcd890   2 minutes ago   367MB
ubuntu             22.04     abc123def456   2 weeks ago     77MB
```

Notice the size difference:
- Ubuntu base: 77MB
- Our image: 367MB (77MB Ubuntu + 290MB for Python, Flask, dependencies)

---

## Part 5: Run Your Web Application

### Step 8: Run the Container

```bash
docker run -d -p 8000:5000 --name python-webapp python-web-app:1.0
```

**Explanation:**
- `docker run` - Creates and starts a container
- `-d` - Detached mode (runs in background)
- `-p 8000:5000` - Maps port 8000 on your machine to port 5000 in container
- `--name python-webapp` - Names the container
- `python-web-app:1.0` - Image to run

**Port Mapping Visualization:**
```
Your Machine          Docker Container
─────────────        ─────────────────
localhost:8000  ──→  0.0.0.0:5000
(your browser)       (Flask app)
```

When you visit `http://localhost:8000`, Docker routes it to the Flask app running on port 5000 inside the container.

---

### Step 9: View Container Logs

```bash
docker logs -f python-webapp
```

**Expected Output:**
```
 * Serving Flask app 'app'
 * Debug mode: off
 * Running on http://0.0.0.0:5000
 * WARNING in app.run(): This is a development server. Do not use it in production.
```

The `-f` flag follows logs in real-time.

---

### Step 10: Test Your Web Application

Open your browser and visit these URLs:

#### Test 1: Basic Endpoint
```
http://localhost:8000/
```

**Expected Response:**
```json
{
  "message": "Hello from Docker Container!",
  "timestamp": "2025-12-05T10:30:15.123456",
  "status": "running"
}
```

#### Test 2: Status Endpoint
```
http://localhost:8000/api/status
```

**Expected Response:**
```json
{
  "status": "online",
  "service": "Python Flask Web App",
  "version": "1.0",
  "timestamp": "2025-12-05T10:30:20.456789"
}
```

#### Test 3: Dynamic Route
```
http://localhost:8000/api/hello/Docker
```

**Expected Response:**
```json
{
  "message": "Hello, Docker!",
  "timestamp": "2025-12-05T10:30:25.789012"
}
```

#### Test 4: Health Check
```
http://localhost:8000/health
```

**Expected Response:**
```json
{
  "status": "healthy"
}
```

---

## Part 6: Container Management

### Step 11: View Running Container Details

```bash
# List all running containers
docker ps

# Output:
# CONTAINER ID   IMAGE              COMMAND           CREATED       STATUS
# abc123def456   python-web-app:1.0 "python3 app.py" 5 minutes ago Up 5 minutes
```

---

### Step 12: Inspect Container

```bash
docker inspect python-webapp
```

This shows detailed information about the container including:
- IP address
- Port bindings
- Environment variables
- Mounted volumes
- And much more...

---

### Step 13: Stop the Container

```bash
docker stop python-webapp
```

The container stops but isn't deleted. Your application is no longer running.

---

### Step 14: Restart the Container

```bash
docker start python-webapp
```

The same container starts again.

---

### Step 15: Remove the Container

```bash
docker rm python-webapp
```

Completely removes the container. You can always create a new one from the image.

---

## Part 7: Understanding the Build Process

### What Happens During `docker build`?

1. **Parse Dockerfile** - Read all instructions
2. **Build Context** - Gather files to send to Docker daemon
3. **Create Layers** - Each instruction creates a layer
4. **Execute Instructions** - Run each layer in sequence
5. **Cache Layers** - Docker caches successful layers
6. **Tag Image** - Apply the specified tag

### Layer Visualization:

```
Dockerfile Instructions              Docker Image Layers
────────────────────              ──────────────────────
FROM ubuntu:22.04          ──→     Layer 1: Ubuntu 22.04 (77MB)
                                           ↓
RUN apt-get update && ...  ──→     Layer 2: Install Python (290MB)
                                           ↓
COPY requirements.txt      ──→     Layer 3: Copy requirements.txt
                                           ↓
COPY app.py                ──→     Layer 4: Copy app.py
                                           ↓
RUN pip3 install ...       ──→     Layer 5: Install Flask
                                           ↓
ENV PYTHONUNBUFFERED=1     ──→     Layer 6: Set environment
                                           ↓
EXPOSE 5000                ──→     Layer 7: Document port
                                           ↓
CMD ["python3", "app.py"]  ──→     Layer 8: Set startup command
                                           ↓
                                    Final Image (367MB)
```

### Docker Layer Cache

On the second build, if you haven't changed the files:
```bash
docker build -t python-web-app:1.0 .
```

**Output:**
```
Using cache for ubuntu:22.04
Using cache for RUN apt-get install
Using cache for COPY requirements.txt
Using cache for COPY app.py
Using cache for RUN pip3 install
Using cache for ENV PYTHONUNBUFFERED=1
Using cache for EXPOSE 5000
Using cache for CMD ["python3", "app.py"]
Successfully built (cached)
```

This is **much faster** because Docker reuses the layers instead of rebuilding them!

---

## Comparison: Ubuntu vs. Official Python Image

### Ubuntu-Based Dockerfile (This Exercise)
```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3 python3-pip
COPY . /app
RUN pip3 install -r requirements.txt
CMD ["python3", "app.py"]
```

**Pros:**
- ✅ Learn system administration
- ✅ Understand Ubuntu/Linux
- ✅ Full control
- ✅ Can install other system packages easily

**Cons:**
- ❌ Larger image (367MB)
- ❌ More build time
- ❌ More maintenance

### Official Python Image (Alternative)
```dockerfile
FROM python:3.11-slim
COPY . /app
WORKDIR /app
RUN pip install -r requirements.txt
CMD ["python3", "app.py"]
```

**Pros:**
- ✅ Smaller image (120MB)
- ✅ Faster to build
- ✅ Less maintenance
- ✅ Optimized for Python

**Cons:**
- ❌ Less control
- ❌ Less learning about system

---

## Common Mistakes to Avoid

### ❌ Mistake 1: Not Running apt-get update First
```dockerfile
# ❌ BAD - apt-get doesn't know about available packages
FROM ubuntu:22.04
RUN apt-get install -y python3

# ✅ GOOD
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3
```

### ❌ Mistake 2: Installing pip Without Python
```dockerfile
# ❌ BAD - Python isn't installed yet
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3-pip

# ✅ GOOD
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3 python3-pip
```

### ❌ Mistake 3: Forgetting to Use -y Flag
```bash
# ❌ BAD - Docker will hang waiting for user input
RUN apt-get install python3

# ✅ GOOD
RUN apt-get install -y python3
```

### ❌ Mistake 4: Flask Binding to localhost Only
```python
# ❌ BAD - Only accessible from within container
app.run(host='127.0.0.1', port=5000)

# ✅ GOOD - Accessible from outside container
app.run(host='0.0.0.0', port=5000)
```

**Important:** For Docker, Flask MUST listen on `0.0.0.0`, not `localhost` or `127.0.0.1`!

### ❌ Mistake 5: Not Cleaning Up Package Manager Cache
```dockerfile
# ❌ BAD - Image is larger than necessary
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3

# ✅ GOOD - Removes cache to reduce size
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y python3 && apt-get clean && rm -rf /var/lib/apt/lists/*
```

---

## Summary: Complete Project Structure

After completing all steps, your project should look like:

```
python-web-app/
├── Dockerfile          # Builds the image
├── app.py              # Flask application
└── requirements.txt    # Python dependencies
```

**File Contents:**

**Dockerfile:**
```dockerfile
FROM ubuntu:22.04
WORKDIR /app
RUN apt-get update && \
    apt-get install -y python3 python3-pip && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
COPY requirements.txt /app/
COPY app.py /app/
RUN pip3 install --no-cache-dir -r requirements.txt
ENV PYTHONUNBUFFERED=1
EXPOSE 5000
CMD ["python3", "app.py"]
```

**requirements.txt:**
```
Flask==2.3.3
Werkzeug==2.3.7
```

**app.py:** (See Step 2 above)

---

## Key Takeaways

| Concept | Key Point |
|---------|-----------|
| **FROM ubuntu:22.04** | Start with minimal OS, you must install everything |
| **apt-get update** | ALWAYS update before installing packages |
| **apt-get install** | Use `-y` flag to avoid interactive prompts |
| **Cleanup commands** | Remove cache to keep image size smaller |
| **host='0.0.0.0'** | MUST bind to 0.0.0.0 for external access in Docker |
| **Port mapping** | `-p 8000:5000` maps your port 8000 to container port 5000 |
| **PYTHONUNBUFFERED** | Ensures logs appear immediately in Docker |
| **Layer caching** | Docker reuses unchanged layers for faster rebuilds |

---

## Next Steps (When Ready)

- Add database support (PostgreSQL, MongoDB)
- Use Docker Compose for multiple services
- Implement health checks
- Add SSL/TLS support
- Optimize image size with multi-stage builds
- Deploy to production (Docker Hub, AWS, Google Cloud)

---

## Quick Reference: Docker Commands

```bash
# Build an image
docker build -t image-name:tag .

# Run a container with port mapping
docker run -d -p 8000:5000 --name container-name image-name:tag

# View logs
docker logs -f container-name

# List running containers
docker ps

# Stop a container
docker stop container-name

# Start a stopped container
docker start container-name

# Remove a container
docker rm container-name

# Inspect container details
docker inspect container-name

# Remove an image
docker rmi image-name:tag

# Execute command in running container
docker exec -it container-name bash
```

---

## Troubleshooting

### Problem: "Cannot connect to http://localhost:8000"
**Solution 1:** Verify port mapping is correct
```bash
docker run -d -p 8000:5000 python-web-app:1.0  # ✅ Correct
docker run -d -p 5000:5000 python-web-app:1.0  # Also works, but use 5000 in browser
```

**Solution 2:** Check if container is running
```bash
docker ps  # Should show your container
```

**Solution 3:** Check logs for errors
```bash
docker logs python-webapp
```

### Problem: "app.py: No such file or directory"
**Solution:** Verify COPY instruction in Dockerfile
```dockerfile
COPY app.py /app/  # Must come AFTER WORKDIR /app
```

### Problem: Flask not starting - "Address already in use"
**Solution:** Port 5000 is in use. Map to different port
```bash
docker run -d -p 8001:5000 python-web-app:1.0
# Now access at http://localhost:8001
```

### Problem: Logs not appearing
**Solution:** Ensure PYTHONUNBUFFERED=1 is in Dockerfile
```dockerfile
ENV PYTHONUNBUFFERED=1
```

### Problem: "Failed to establish a new connection"
**Solution:** Flask must bind to 0.0.0.0, not 127.0.0.1
```python
app.run(host='0.0.0.0', port=5000)  # ✅ Correct
```

### Problem: Container exits immediately
**Solution:** Check logs to see the error
```bash
docker logs python-webapp
# Look for error messages and fix accordingly
```

---

## Debugging Commands

```bash
# Interactive shell into running container
docker exec -it python-webapp bash

# Check if port is listening inside container
docker exec python-webapp netstat -tlnp | grep 5000

# Check environment variables
docker exec python-webapp env

# Run command inside container without entering shell
docker exec python-webapp python3 -c "import flask; print(flask.__version__)"
```

---

## Conclusion

You've successfully created a Python web application in Docker using Ubuntu as the base image! You now understand:

- ✅ How to use Ubuntu as a base image
- ✅ How to install Python and pip on Ubuntu
- ✅ The differences between using OS vs. language-specific images
- ✅ How to containerize a Flask web application
- ✅ How to map ports and access web services
- ✅ Docker layer caching and build optimization
- ✅ Best practices for building efficient images

**Congratulations!** You're ready to containerize Python web applications! 🎉
