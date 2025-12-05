## Objective
Learn how to create a Dockerfile that containerizes a basic Python application, understanding each instruction step-by-step.

---

## What You'll Learn
- Basic Dockerfile structure and syntax
- Common Dockerfile instructions
- How to build and run a Docker image
- Best practices for containerizing Python applications

---

## Prerequisites
- Docker installed on your system ([Install Docker](https://docs.docker.com/get-docker/))
- Basic knowledge of Python
- A text editor (VS Code, Notepad, etc.)
- Terminal/Command Prompt access

---

## Part 1: Create a Simple Python Application

### Step 1: Create a Project Directory

```bash
# Create a new folder for our project
mkdir my-python-app
cd my-python-app
```

**Explanation**: We're creating a dedicated folder to organize our application files. All Dockerfile components will live here.

---

### Step 2: Create a Simple Python Script

Create a file named `app.py` with the following content:

```python
#!/usr/bin/env python3
import time
from datetime import datetime

print("=" * 50)
print("Welcome to My Python Docker Application!")
print("=" * 50)

while True:
    current_time = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    print(f"[{current_time}] Application is running...")
    time.sleep(5)
```

**Explanation**: 
- This is a simple Python script that prints a welcome message and then displays the current time every 5 seconds
- The `while True:` loop keeps the application running continuously
- This mimics a real-world application that needs to stay active (like a web server or background worker)

---

### Step 3: Create a Requirements File

Create a file named `requirements.txt`:

```
# Empty for now (our simple app has no external dependencies)
```

**Explanation**: 
- `requirements.txt` lists all Python package dependencies
- This file tells Docker what packages to install when building the image
- Even though our app has no external dependencies, this is a best practice to include
- In real projects, you'd list packages like: `Flask==2.3.0`, `requests==2.31.0`, etc.

---

## Part 2: Understanding Dockerfile Instructions

Now let's understand the core Dockerfile instructions before we write one.

### Key Dockerfile Instructions

| Instruction | Purpose | Example |
|---|---|---|
| **FROM** | Base image to start from | `FROM python:3.11-slim` |
| **WORKDIR** | Sets working directory in container | `WORKDIR /app` |
| **COPY** | Copy files from host to container | `COPY . /app` |
| **RUN** | Execute commands during build | `RUN pip install -r requirements.txt` |
| **EXPOSE** | Document which ports the app uses | `EXPOSE 8000` |
| **CMD** | Default command to run when container starts | `CMD ["python", "app.py"]` |
| **ENV** | Set environment variables | `ENV PYTHONUNBUFFERED=1` |

---

## Part 3: Create Your Dockerfile

### Step 4: Write Your First Dockerfile

Create a file named `Dockerfile` (no extension) in your project directory:

```dockerfile
# Use the official Python runtime as a parent image
FROM python:3.11-slim

# Set the working directory in the container to /app
WORKDIR /app

# Copy the current directory contents into the container at /app
COPY . /app

# Install any needed packages specified in requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Make port 8000 available to the world outside this container
# (Not strictly needed for our app, but good practice)
EXPOSE 8000

# Define environment variable to ensure Python output is unbuffered
ENV PYTHONUNBUFFERED=1

# Run app.py when the container launches
CMD ["python", "app.py"]
```

---

### Step 5: Detailed Explanation of Each Line

#### Line 1: `FROM python:3.11-slim`
```dockerfile
FROM python:3.11-slim
```

**What it does:**
- Specifies the base image from which to build
- `python:3.11` - We use the official Python image with Python version 3.11 installed
- `-slim` - A lightweight variant of the image (smaller file size)

**Why:** Instead of starting from scratch and installing Python ourselves, we start with a pre-made image that already has Python configured. This saves time and ensures Python is properly installed.

**File Size Reference:**
- `python:3.11` - ~1GB
- `python:3.11-slim` - ~150MB

---

#### Line 3: `WORKDIR /app`
```dockerfile
WORKDIR /app
```

**What it does:**
- Sets the working directory inside the container to `/app`
- All subsequent commands will run from this directory
- Creates the directory if it doesn't exist

**Why:** This is like navigating to a folder in your file system before running commands. It keeps our files organized and prevents chaos if multiple apps are in the same image.

**Analogy:** It's like doing `cd /app` in a terminal before starting work.

---

#### Line 5: `COPY . /app`
```dockerfile
COPY . /app
```

**What it does:**
- Copies all files from your local machine (the `.` means current directory)
- Pastes them into the container at `/app`

**Breakdown:**
- `.` (source) - All files in the directory where the Dockerfile is located
- `/app` (destination) - The directory inside the container

**Example:** If you have:
```
my-python-app/
  ├── Dockerfile
  ├── app.py
  └── requirements.txt
```

After `COPY . /app`, the container will have:
```
/app/
  ├── Dockerfile
  ├── app.py
  └── requirements.txt
```

---

#### Line 8: `RUN pip install --no-cache-dir -r requirements.txt`
```dockerfile
RUN pip install --no-cache-dir -r requirements.txt
```

**What it does:**
- Executes the command `pip install -r requirements.txt` during the build process
- Installs all Python packages listed in `requirements.txt`
- `--no-cache-dir` - Tells pip not to save package cache (reduces image size)

**Why:** This ensures all required Python packages are installed in the image before the container runs.

**When this runs:** During the `docker build` phase, NOT when the container starts.

---

#### Line 11: `EXPOSE 8000`
```dockerfile
EXPOSE 8000
```

**What it does:**
- Documents that the application listens on port 8000
- **Important:** This does NOT actually publish the port; it's informational

**Why:** It informs users of the image what ports the application expects to use.

**Note:** To actually map ports, you use the `-p` flag when running the container:
```bash
docker run -p 8000:8000 my-python-app
```

---

#### Line 14: `ENV PYTHONUNBUFFERED=1`
```dockerfile
ENV PYTHONUNBUFFERED=1
```

**What it does:**
- Sets an environment variable inside the container
- `PYTHONUNBUFFERED=1` tells Python to output logs immediately instead of buffering them

**Why:** Without this, you might not see print statements from your Python app in real-time when viewing container logs. This is especially important for debugging.

**Effect:**
- ✅ With `PYTHONUNBUFFERED=1` - Logs appear immediately
- ❌ Without it - Logs may be delayed or buffered

---

#### Line 17: `CMD ["python", "app.py"]`
```dockerfile
CMD ["python", "app.py"]
```

**What it does:**
- Specifies the default command to run when the container starts
- Equivalent to typing `python app.py` in your terminal

**Format Explanation:**
- `CMD ["python", "app.py"]` is the **JSON/exec form** (recommended)
- This is better than shell form because it doesn't require a shell

**Important Difference:**
```dockerfile
# ✅ Recommended (exec form)
CMD ["python", "app.py"]

# ⚠️ Also works but less preferred (shell form)
CMD python app.py
```

---

## Part 4: Build Your Docker Image

### Step 6: Build the Image

Navigate to your project directory and run:

```bash
docker build -t my-python-app:1.0 .
```

**Explanation:**
- `docker build` - Tells Docker to build an image from a Dockerfile
- `-t my-python-app:1.0` - Tags your image with a name and version
  - `my-python-app` is the image name
  - `1.0` is the version tag
- `.` - Tells Docker the Dockerfile is in the current directory

**Expected Output:**
```
Sending build context to Docker daemon  2.048kB
Step 1/7 : FROM python:3.11-slim
 ---> a1234567890ab
Step 2/7 : WORKDIR /app
 ---> Running in abc1234567890
 ---> a1234567890ab
...
Step 7/7 : CMD ["python", "app.py"]
 ---> Running in abc1234567890
 ---> a1234567890ab
Successfully built a1234567890ab
Successfully tagged my-python-app:1.0
```

---

### Step 7: Verify the Image Was Created

```bash
docker images
```

You should see your image listed:

```
REPOSITORY        TAG       IMAGE ID       CREATED        SIZE
my-python-app     1.0       a1234567890ab  2 minutes ago   123MB
```

---

## Part 5: Run Your Docker Container

### Step 8: Run the Container

```bash
docker run -d --name my-running-app my-python-app:1.0
```

**Explanation:**
- `docker run` - Creates and starts a new container from the image
- `-d` - Runs in detached mode (background)
- `--name my-running-app` - Names the container for easy reference
- `my-python-app:1.0` - The image to run

---

### Step 9: View Container Logs

```bash
docker logs -f my-running-app
```

**Explanation:**
- `docker logs` - Shows the output from the running container
- `-f` - Follows the logs in real-time (like `tail -f`)
- You should see your application's output updating every 5 seconds

**Expected Output:**
```
==================================================
Welcome to My Python Docker Application!
==================================================
[2025-12-05 10:30:15] Application is running...
[2025-12-05 10:30:20] Application is running...
[2025-12-05 10:30:25] Application is running...
```

---

### Step 10: Interact with the Container

```bash
# List running containers
docker ps

# Stop the container
docker stop my-running-app

# Start it again
docker start my-running-app

# Remove the container
docker rm my-running-app
```

---

## Part 6: Understanding the Build Process

### What Happens When You Run `docker build`?

1. **Read the Dockerfile** - Docker reads each instruction in order
2. **Create layers** - Each `RUN`, `COPY`, etc. creates a new layer
3. **Execute instructions** - Each layer is built on top of the previous one
4. **Cache layers** - Docker caches layers for faster rebuilds
5. **Create image** - The final result is your Docker image

### Visualization:

```
Dockerfile Instructions              Docker Image Layers
────────────────────              ──────────────────────
FROM python:3.11-slim      ──→     [Base Python 3.11 Image]
                                           ↓
WORKDIR /app               ──→     [+ Set working dir]
                                           ↓
COPY . /app                ──→     [+ Copy files]
                                           ↓
RUN pip install ...        ──→     [+ Install dependencies]
                                           ↓
EXPOSE 8000                ──→     [+ Document port]
                                           ↓
ENV PYTHONUNBUFFERED=1     ──→     [+ Set environment]
                                           ↓
CMD ["python", "app.py"]   ──→     [+ Set command]
                                           ↓
                                    Final Docker Image
```

---

## Common Mistakes to Avoid

### ❌ Mistake 1: Forgetting the COPY Instruction
```dockerfile
# ❌ BAD - Your app code isn't in the container!
FROM python:3.11-slim
WORKDIR /app
RUN pip install -r requirements.txt
CMD ["python", "app.py"]

# ✅ GOOD
FROM python:3.11-slim
WORKDIR /app
COPY . /app                  # ← Don't forget this!
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

### ❌ Mistake 2: Wrong Working Directory
```dockerfile
# ❌ BAD - COPY puts files in root, not /app
FROM python:3.11-slim
COPY . /app
WORKDIR /app  # ← Set WORKDIR first!
RUN pip install -r requirements.txt
```

### ❌ Mistake 3: Not Installing Dependencies Before Running
```dockerfile
# ❌ BAD - App runs before packages are installed
FROM python:3.11-slim
WORKDIR /app
COPY . /app
CMD ["python", "app.py"]
RUN pip install -r requirements.txt  # ← Too late!

# ✅ GOOD
FROM python:3.11-slim
WORKDIR /app
COPY . /app
RUN pip install -r requirements.txt  # ← Install first
CMD ["python", "app.py"]
```

---

## Summary: Complete Project Structure

After completing all steps, your project should look like this:

```
my-python-app/
├── Dockerfile          # Contains build instructions
├── app.py              # Your Python application
├── requirements.txt    # Python dependencies
```

**Dockerfile Contents:**
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY . /app
RUN pip install --no-cache-dir -r requirements.txt
EXPOSE 8000
ENV PYTHONUNBUFFERED=1
CMD ["python", "app.py"]
```

---

## Key Takeaways

| Concept | What to Remember |
|---------|-----------------|
| **FROM** | Always start with a base image |
| **WORKDIR** | Set working directory early |
| **COPY** | Bring your app into the container |
| **RUN** | Execute setup commands during build |
| **EXPOSE** | Document ports (informational only) |
| **ENV** | Set environment variables for runtime |
| **CMD** | Define the default startup command |

---

## Next Steps (When Ready)

Once you're comfortable with this basic exercise, explore:
- Multi-stage builds to reduce image size
- Using `.dockerignore` file to exclude files
- Building web applications (Flask, Django)
- Working with databases in Docker
- Docker Compose for multi-container apps
- Best practices and optimization techniques

---

## Quick Reference: Docker Commands

```bash
# Build an image
docker build -t image-name:tag .

# List images
docker images

# Run a container
docker run -d --name container-name image-name:tag

# View logs
docker logs -f container-name

# List running containers
docker ps

# Stop a container
docker stop container-name

# Remove a container
docker rm container-name

# Remove an image
docker rmi image-name:tag
```

---

## Troubleshooting

### Container exits immediately
**Problem:** Container starts and stops right away
**Solution:** Check logs with `docker logs container-name` to see the error

### "No such file or directory"
**Problem:** app.py or requirements.txt not found
**Solution:** Verify `COPY . /app` is in your Dockerfile and files exist in your project

### Logs not showing
**Problem:** Can't see Python print statements
**Solution:** Make sure you have `ENV PYTHONUNBUFFERED=1` in your Dockerfile

### Port already in use
**Problem:** Error when trying to map ports
**Solution:** Change port mapping: `docker run -p 9000:8000 image-name`

---

## Conclusion

You've successfully created your first Dockerfile! You now understand:
- ✅ How to structure a Dockerfile
- ✅ The purpose of each instruction
- ✅ How to build and run containers
- ✅ Best practices for Python applications

Congratulations on taking your first step into containerization! 🎉
