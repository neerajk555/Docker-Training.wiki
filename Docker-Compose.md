# Intro Lab: Docker Compose Basics

## 1. Lab Overview
Learn what Docker Compose is and build a simple multi‑container application (a Python web app + Redis). You'll write a `docker-compose.yml`, bring the stack up, inspect containers, view logs, make a code change (in dev mode), and tear everything down safely.

| Item | Details |
|------|---------|
| Estimated Time | 25–35 minutes |
| Skill Level | Beginner |
| Core Concepts | Multi‑container apps, service definitions, networking, volumes, environment variables |

---
## 2. What Is Docker Compose?
Docker Compose is a tool that lets you define and run multi‑container Docker applications using a single YAML file. Instead of manually running `docker run` for each container (and wiring networks, volumes, env vars yourself), you describe *services* and their relationships declaratively, then launch everything with one command.

**Key Benefits:**
- One file = full application topology
- Built‑in isolated network per project (automatic DNS by service name)
- Consistent local dev environment
- Easy start/stop/scale/clean lifecycle
- Reusable for CI or production (with overrides)

---
## 3. Final Result (Architecture)
```
                +--------------------+
Browser  --->   |  web (Flask app)   |  (Exposes port 8000 on host)
                |  Talks to Redis    |
                +----------+---------+
                           |
                           v
                    +-------------+
                    |  redis      |
                    |  key store  |
                    +-------------+
```
The Flask app stores a page view counter in Redis.

---
## 4. Prerequisites
- Installed: Docker Engine + Docker Compose Plugin (Docker Desktop covers this on Windows/macOS)
- Command shell: `cmd.exe` (Windows) or any POSIX shell like `bash` (Ubuntu/Linux)
- Basic knowledge of Docker images & containers

**For Ubuntu users:** Install Docker if not already done:
```bash
# Update package index
sudo apt update

# Install Docker (if not installed)
sudo apt install docker.io docker-compose-plugin

# Add your user to docker group (to avoid sudo)
sudo usermod -aG docker $USER

# Log out and back in, then test
docker --version
```

Verify compose is available:
```bash
docker compose version
```

---
## 5. Project Structure
You will create these files:
```
compose-lab/
  app.py
  requirements.txt
  Dockerfile
  docker-compose.yml
```
A bind mount will map your source code into the running web container for quick iteration (dev convenience).

---
## 6. Step‑By‑Step Instructions

Each step now has: Why (purpose) / Do (commands or file contents) / Verify (how you know it worked) / Troubleshoot (common fixes).

Legend:
- Why: Context—why the action matters in a Compose workflow.
- Do: Exact commands or file contents to apply.
- Verify: Observable outcome proving success.
- Troubleshoot: Fast hints if expected result not achieved.

### Step 1: Create a Working Directory
**Why:** Keep all related files isolated; Compose will derive a default project name from this folder.

**Do:**
Windows:
```cmd
mkdir compose-lab
cd compose-lab
```

Ubuntu/Linux:
```bash
mkdir compose-lab
cd compose-lab
```

**Verify:** 
- Run `pwd` (Ubuntu) or `cd` (Windows) to see current directory path - should end with `compose-lab`
- Run `ls` (Ubuntu) or `dir` (Windows) - should show empty directory

**Troubleshoot:** If `mkdir` fails, ensure you have permissions in the current directory (avoid system protected paths).

### Step 2: Create `app.py`
**Why:** This is the Python Flask application that will connect to Redis and increment a counter. Keeping code minimal highlights Compose networking (service name DNS) rather than app complexity.

**Do:** 
1. Open a text editor:
   - **Ubuntu:** `nano app.py` or `code app.py` (VS Code) or `gedit app.py`
   - **Windows:** Notepad, VS Code, etc.
2. Copy and paste this code:

Create `app.py` with:
```python
from flask import Flask
import os
import redis

app = Flask(__name__)

# Redis connection (service name 'redis' becomes hostname via Compose DNS)
redis_host = os.getenv("REDIS_HOST", "redis")
redis_port = int(os.getenv("REDIS_PORT", "6379"))
r = redis.Redis(host=redis_host, port=redis_port, decode_responses=True)

@app.route("/")
def index():
    count = r.incr("hits")
    return f"Hello from Docker Compose! Page viewed {count} times.\n"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8000)
```

3. Save the file as `app.py` in your `compose-lab` directory
   - **Ubuntu:** If using `nano`, press `Ctrl+X`, then `Y`, then `Enter`

**Verify:**
- Run `ls` (Ubuntu) or `dir` (Windows) and you should see `app.py` listed
- Check file size: `ls -la` (Ubuntu) or `dir` (Windows) - should be around 600+ bytes
- (Optional) Run a quick syntax check if Python is installed: `python3 -m py_compile app.py` (Ubuntu) or `python -m py_compile app.py` (Windows)

**Troubleshoot:** `ModuleNotFoundError` later? Likely missing dependency in `requirements.txt` or network issue reaching Redis (check service names).

### Step 3: Create `requirements.txt`
**Why:** Pin dependencies for reproducible image builds and caching efficiency.

**Do:**
1. Open a text editor:
   - **Ubuntu:** `nano requirements.txt` or `echo -e "flask==3.0.3\nredis==5.0.1" > requirements.txt`
   - **Windows:** Use text editor of choice
2. Type exactly these two lines:
```text
flask==3.0.3
redis==5.0.1
```
3. Save as `requirements.txt` in your `compose-lab` directory

**Verify:** 
- Run `ls` (Ubuntu) or `dir` (Windows) and see both `app.py` and `requirements.txt` 
- Check content: `cat requirements.txt` (Ubuntu) or open file (Windows) - should have exactly two lines

**Troubleshoot:** If build later fails on `pip install`, check spelling or version availability (`pip install redis==5.0.1` locally to confirm).

### Step 4: Create `Dockerfile`
**Why:** Defines the image for the `web` service—what runtime, dependencies, and command it uses. We separate build context from runtime. Using `python:3.12-slim` keeps image smaller than full `python`.

**Do:**
1. Create the Dockerfile:
   - **Ubuntu:** `nano Dockerfile` or use the cat command below
   - **Windows:** Use text editor of choice

**Ubuntu Quick Method:**
```bash
cat > Dockerfile << 'EOF'
# Simple production-like image (no dev tools baked in)
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 8000
CMD ["python", "app.py"]
EOF
```

2. **Manual Method** - Copy and paste this content:
```Dockerfile
# Simple production-like image (no dev tools baked in)
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 8000
CMD ["python", "app.py"]
```
3. Save as `Dockerfile` (no extension) in your `compose-lab` directory

**Verify:** 
- Run `ls` (Ubuntu) or `dir` (Windows) - should now see 3 files: `app.py`, `requirements.txt`, `Dockerfile`
- Optional test: `docker build .` should succeed

**Troubleshoot:** If build fails at dependency step, ensure network access (proxy/firewall) or adjust base image (try `python:3.12-bookworm` for more system libs).

### Step 5: Create `docker-compose.yml`
**Why:** Declaratively describes how containers (services) relate: build instruction, runtime configuration, ports, volumes, dependencies, and data persistence.

**Do:**
1. Create the docker-compose.yml:
   - **Ubuntu:** `nano docker-compose.yml` or use the cat command below
   - **Windows:** Use text editor of choice

**Ubuntu Quick Method:**
```bash
cat > docker-compose.yml << 'EOF'
services:
  web:
    build: .
    container_name: compose_web
    ports:
      - "8000:8000"         # host:container
    environment:
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    volumes:
      - ./app.py:/app/app.py:ro  # Hot reload by restarting (simple dev tweak)
    depends_on:
      - redis

  redis:
    image: redis:7-alpine
    container_name: compose_redis
    # No port published externally; accessible inside Compose network by name 'redis'
    volumes:
      - redis_data:/data

volumes:
  redis_data:
EOF
```

2. **Manual Method** - Copy and paste this EXACTLY (YAML is sensitive to indentation - use spaces, not tabs):
```yaml
services:
  web:
    build: .
    container_name: compose_web
    ports:
      - "8000:8000"         # host:container
    environment:
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    volumes:
      - ./app.py:/app/app.py:ro  # Hot reload by restarting (simple dev tweak)
    depends_on:
      - redis

  redis:
    image: redis:7-alpine
    container_name: compose_redis
    # No port published externally; accessible inside Compose network by name 'redis'
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```
3. Save as `docker-compose.yml` in your `compose-lab` directory

**Verify:** 
- Run `ls` (Ubuntu) or `dir` (Windows) - should now see 4 files total
- Run this validation command:
```bash
docker compose config
```
It should output a normalized version of your file without errors.

**Troubleshoot:** YAML indentation errors are common. Ensure spaces (no tabs) and consistent nesting. If scaling later, remove `container_name` from services that need multiple replicas.

### Step 6: Build & Start
**Why:** Build images (if needed) and start the multi‑container stack with one command. `--build` ensures rebuild if Dockerfile changed.

**Do:**
1. Ensure you're in the `compose-lab` directory:
   - **Ubuntu:** `pwd` should show path ending in `compose-lab`
   - **Windows:** `cd` should show the path
2. Run this command (it will take 1-2 minutes first time):
```bash
docker compose up --build
```
3. **Wait and watch the logs** - you'll see:
   - Building the web service 
   - Downloading Redis image
   - Starting containers
   - Redis: `* Ready to accept connections`
   - Flask: `* Running on all addresses (0.0.0.0)`

**Verify:**
1. Leave the terminal running (don't close it)
2. Open a web browser 
3. Go to: `http://localhost:8000`
4. You should see: "Hello from Docker Compose! Page viewed 1 times."
5. Refresh the page - the number should increase each time

**Troubleshoot:**
- Port conflict: Change left side of `8000:8000` to free port (e.g., `8080:8000`).
- Redis connection errors: Check service name matches `REDIS_HOST` (should be `redis`).
- Build cache issues: Use `docker compose build --no-cache`.

**To Stop:** Press `Ctrl+C` in the terminal

**Detached Mode (runs in background):**
```bash
docker compose up -d --build
```

### Step 7: Observe & Explore
**Why:** Understand runtime state, inspect logs, and interactively explore containers—foundational operational skills.

**Do:**
List services/containers:
```cmd
docker compose ps
```
Follow logs (all services):
```cmd
docker compose logs -f
```
Filter to one service:
```cmd
docker compose logs -f web
```
Open a shell in the web container:
```cmd
docker compose exec web sh
```
Inside the container you can run:
```sh
pip list
exit
```

**Verify:** `ps` shows both `web` and `redis` in `running` state; logs show HTTP requests when you refresh the browser.

**Troubleshoot:** `exec` failing? Container might not be running—recheck with `docker compose ps` or restart with `docker compose up -d`.

### Step 8: Make a Code Change
**Why:** Demonstrates iterative development workflow: edit code locally, restart container (since we mounted file read‑only) and retain Redis data across restarts.

**Do:** Edit the return string in `app.py` (e.g., change "Hello" to "Hi"). Then:
```cmd
docker compose restart web
```

**Verify:** Refresh the page—text updates; hit counter did NOT reset (data persisted in volume).

**Troubleshoot:** No change? Confirm you're editing the correct `app.py` file; ensure the bind mount path matches. If you made the file writable, remove `:ro` or ensure editor saved the change.

### Step 9: Demonstrate Environment Variables (Optional)
**Why:** Environment variables let you adjust runtime behavior without rebuilding images—critical for config separation.

**Do:** Add to `docker-compose.yml` under `web`:
```yaml
    environment:
      - REDIS_HOST=redis
      - REDIS_PORT=6379
      - APP_GREETING=Hi Compose
```
Modify code (near the `return`):
```python
greeting = os.getenv("APP_GREETING", "Hello")
return f"{greeting} from Docker Compose! Page viewed {count} times.\n"
```
Apply changes:
```cmd
docker compose up -d --build web
```

**Verify:** Browser now shows the custom greeting string.

**Troubleshoot:** Still shows old greeting? Container may not have restarted—run `docker compose restart web` or ensure you rebuilt if you changed the Dockerfile (not needed for just compose env var changes).

### Step 10: (Optional) Scale a Stateless Worker
**Why:** Show horizontal scaling concept—multiple identical containers for a service (only works without fixed `container_name` & unique host ports).

**Do:** Add in `docker-compose.yml` (do NOT set `container_name` here):
```yaml
  worker:
    image: alpine:3.20
    command: sh -c 'while true; do echo "worker tick"; sleep 5; done'
```
Start single instance:
```cmd
docker compose up -d worker
```
Scale to three:
```cmd
docker compose up -d --scale worker=3
```
List:
```cmd
docker compose ps
```

**Verify:** Three worker containers appear with incrementing suffix numbers.

**Troubleshoot:** Scaling fails? Remove `container_name` from worker. Conflicting ports? Ensure worker doesn’t publish a fixed host port.

**Note:** The `web` service cannot be scaled with a fixed `container_name`. Remove that line if you want multiple `web` instances behind a reverse proxy.

---
## 7. Cleaning Up
Stop and remove containers, network, and orphaned resources (keeps named volumes by default):
```cmd
docker compose down
```
Remove volumes too (destroys Redis data):
```cmd
docker compose down -v
```
Remove built images (if desired):
```cmd
docker image prune -f
```

---
## 8. Troubleshooting Tips
| Symptom | Command / Fix |
|---------|----------------|
| Service stuck starting | `docker compose logs SERVICE` |
| Port already in use | Change left side of `8000:8000` (e.g. `8080:8000`) |
| Code change not reflected | `docker compose restart web` (bind mount is read‑only here for safety) |
| Redis data not persisting | Ensure named volume `redis_data` exists: `docker volume ls` |
| DNS not resolving `redis` | Make sure both services are in same compose file/project; run `docker compose ps` |

---
## 9. Key Concepts Recap
- Each service gets an isolated container and a hostname equal to its service name.
- Named volumes survive `down` (without `-v`).
- `depends_on` controls start order (not health); for production consider proper healthchecks/retries.
- Scaling only works on services **without** fixed `container_name` and **without** host port conflicts.
- Compose YAML is declarative; `docker compose up` converges actual state to desired state.

---
## 10. Extension Ideas (Optional Challenges)
1. Add a Postgres service and store counts in a table.
2. Introduce a `.env` file and replace hardcoded environment values.
3. Split dev vs prod overrides (`docker-compose.override.yml`) enabling live code reload with `flask --reload`.
4. Add a healthcheck to Redis and a `restart: unless-stopped` policy.
5. Add an Nginx reverse proxy in front of the Flask app.

---
## 11. Quick Reference Commands
```cmd
# Build & start (foreground)
docker compose up --build
# Detached
docker compose up -d
# List services
docker compose ps
# Tail logs
docker compose logs -f web
# Run a one-off command
docker compose exec web sh
# Scale a service
docker compose up -d --scale worker=3
# Stop & remove
docker compose down
# Full cleanup (with volumes)
docker compose down -v
```

---
## 12. Summary
You defined a multi‑container application with a single YAML file, leveraged service name DNS, persisted data with a named volume, modified runtime configuration via environment variables, explored logs and scaling, and practiced lifecycle commands. This foundation transfers directly to more complex stacks (databases, queues, reverse proxies, background workers) while keeping local development simple and reproducible.

Happy containerizing!
