## Objective
Learn the basics of Docker Compose by running a simple web application and a database together.

---

## What is Docker Compose?

Docker Compose helps you run **multiple containers at once** with just one command. Instead of typing long commands for each container, you write everything in a simple file called `docker-compose.yml`.

**Think of it like this:**
- Without Docker Compose: Start container 1, start container 2, start container 3... (tedious)
- With Docker Compose: Write config once, run all with one command `docker-compose up`

---

## Prerequisites

You need:
1. **Docker installed** (comes with Docker Compose)
2. **A text editor** (Notepad, VS Code, etc.)
3. **A command line** (CMD, PowerShell, or Terminal)

Check if Docker works:
```bash
docker --version
docker-compose --version
```

---

## What We're Building

A simple application with 2 containers:
- **Web App**: A basic Python web page (displays "Hello World" + shows database info)
- **Database**: Simple MySQL database (stores simple data)

That's it! No complex code.

---

## Step 1: Create Your Project Folder

Create a folder where all your files will go.

**Commands:**
```bash
mkdir my-docker-app
cd my-docker-app
```

That's it! You're ready to create files inside this folder.

---

## Step 2: Create a Simple Python Web App

Create a file named `app.py` in your folder with this simple code:

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return '''
    <h1>Hello World! 🚀</h1>
    <p>This is my first Docker Compose app!</p>
    <p>The web app and database are running together.</p>
    '''

@app.route('/database')
def database():
    return '''
    <h1>Database Status</h1>
    <p>If you can see this, both the web app and database are working!</p>
    '''

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
```

**That's all!** This creates a simple web page when you visit the app.

### What does this code do?
- `Flask` creates a web server
- `/` route shows "Hello World" 
- `/database` route shows a database status page
- `host='0.0.0.0'` makes it accessible from outside the container
- `port=5000` runs it on port 5000

---

## Step 3: Create a Requirements File

Create a file named `requirements.txt` with this content:

```
Flask==2.3.0
```

**What is this?** This tells Docker which Python packages to install. For our simple app, we only need Flask.

---

## Step 4: Create a Dockerfile

Create a file named `Dockerfile` with this content:

```dockerfile
FROM python:3.9

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

### What each line means:

| Line | What it does |
|------|-------------|
| `FROM python:3.9` | Start with a pre-built Python image |
| `WORKDIR /app` | Set up a folder called `/app` inside the container |
| `COPY requirements.txt .` | Copy requirements.txt into the container |
| `RUN pip install -r requirements.txt` | Install Flask (from requirements.txt) |
| `COPY app.py .` | Copy our Python app into the container |
| `EXPOSE 5000` | Tell Docker our app uses port 5000 |
| `CMD ["python", "app.py"]` | Start the app when container runs |

**That's it!** Much simpler than before.

---

## Step 5: Create the Docker Compose File

Create a file named `docker-compose.yml` with this content:

```yaml
version: '3.8'

services:
  
  web:
    build: .
    container_name: my-web-app
    ports:
      - "5000:5000"
    depends_on:
      - db
  
  db:
    image: mysql:5.7
    container_name: my-database
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: mydb
    ports:
      - "3306:3306"
```

### What each part does:

**`version: '3.8'`** - Version of Docker Compose format (latest version)

**`services:`** - List of containers to run

**`web:` (Web Service)**
- `build: .` - Build using the Dockerfile in current folder
- `container_name: my-web-app` - Name of the container
- `ports: "5000:5000"` - Connect port 5000 on your computer to port 5000 in container
- `depends_on: db` - Start database first, then web app

**`db:` (Database Service)**
- `image: mysql:5.7` - Use pre-made MySQL image (no need to build)
- `container_name: my-database` - Name of the container
- `environment:` - Settings for MySQL
  - `MYSQL_ROOT_PASSWORD: root` - Root password is "root"
  - `MYSQL_DATABASE: mydb` - Create a database called "mydb"
- `ports: "3306:3306"` - Port for database access

**That's it!** Everything in one simple file.

---

## Step 6: Your Project Folder

Your folder should now look like this:

```
my-docker-app/
├── docker-compose.yml    ← Main file (tells Docker what to run)
├── Dockerfile            ← Instructions for building web app
├── app.py                ← The web app
└── requirements.txt      ← What Python packages to install
```

**That's all you need!** No database scripts, no subfolders - just 4 files.

---

## Step 7: Start Your Application

Open command line in your project folder and run:

```bash
docker-compose up
```

**Wait!** You should see something like:

```
Creating my-database ... done
Creating my-web-app ... done
web_1  |  * Running on http://0.0.0.0:5000
```

If you see this, **it worked!** 🎉

To stop the app, press `Ctrl+C` in the command line.

### Run in Background (Optional)

Want the command line back? Run:

```bash
docker-compose up -d
```

The `-d` means "detached" (run in background).

---

## Step 8: Visit Your Web App

Open your web browser and go to:

```
http://localhost:5000/
```

**You should see:**
```
Hello World! 🚀

This is my first Docker Compose app!
The web app and database are running together.
```

**Congratulations!** Your first Docker Compose app is running! 🎉

### Try Another Page

Go to: `http://localhost:5000/database`

You should see:
```
Database Status

If you can see this, both the web app and database are working!
```

---

## Step 9: Stop Your Application

### Option 1: Stop Running in Terminal
If you ran `docker-compose up` (without -d), press:
```bash
Ctrl+C
```

### Option 2: Stop Background Application
If you ran `docker-compose up -d`, stop it with:
```bash
docker-compose stop
```

### View Logs

Want to see what's happening? Use:
```bash
docker-compose logs
```

Or follow the logs in real-time:
```bash
docker-compose logs -f
```

## Step 10: Delete Everything When Done

Want to clean up? Use:

```bash
docker-compose down
```

This stops and removes both containers. Easy!

---

## Key Concepts (Simple!)

### 1. **Services**
Containers that work together. Here: web app + database.

### 2. **Ports**
- `5000:5000` = access web app at `localhost:5000`
- `3306:3306` = database listens on port 3306

### 3. **Environment Variables**
Settings passed to containers. Like `MYSQL_ROOT_PASSWORD: root` tells MySQL what password to use.

### 4. **depends_on**
Means "start database first, then web app". Simple!

---

## Common Problems & Solutions

### Problem: "Port 5000 is already in use"
**Solution:** Change the port in `docker-compose.yml`:
```yaml
ports:
  - "5001:5000"  # Use 5001 instead
```
Then visit: `http://localhost:5001`

### Problem: "Cannot connect to database"
**Solution:** Wait a few seconds. MySQL takes time to start. Then try again.

### Problem: "docker-compose command not found"
**Solution:** Docker Compose isn't installed. Install Docker Desktop again.

### Problem: "Connection refused"
**Solution:** Make sure both containers are running:
```bash
docker-compose ps
```

---

## What You Learned

✅ Created a simple Python web app  
✅ Created a Dockerfile to package it  
✅ Created a docker-compose.yml file  
✅ Started multiple containers with one command  
✅ Accessed your app in a browser  
✅ Cleaned up everything  

**You're now a Docker Compose beginner!** 🚀

---

## Next Steps (Try These)

1. **Modify the web app** - Edit `app.py`, add a new route like `/hello`
2. **Change the port** - Edit `docker-compose.yml`, change `5000:5000` to `8000:5000`
3. **Add more routes** - Add more pages to your Flask app
4. **Use a different database** - Try PostgreSQL instead of MySQL (just change one line in docker-compose.yml)

---

## Quick Reference

| Command | What it does |
|---------|-------------|
| `docker-compose up` | Start all containers |
| `docker-compose up -d` | Start in background |
| `docker-compose stop` | Stop all containers |
| `docker-compose down` | Stop and remove containers |
| `docker-compose ps` | Show running containers |
| `docker-compose logs` | Show what's happening |
| `docker-compose logs -f` | Show logs in real-time |

**That's all you need to know!**
