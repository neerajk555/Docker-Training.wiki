# Build and Push a Docker Image to Docker Hub
 
A beginner-friendly walkthrough for building a Docker image and pushing it to a public Docker Hub repository, using VS Code and an Ubuntu terminal.
 
## Step 1: Create a Docker Hub account
 
1. Go to https://hub.docker.com in your browser
2. Click **Sign Up**, choose a username (this username matters — you'll use it in your image name later), enter your email and password
3. Verify your email if prompted
This account is your public registry — like GitHub but for container images.
 
## Step 2: Create a project folder and open it in VS Code
 
```bash
mkdir ~/docker-demo
cd ~/docker-demo
code .
```
 
`code .` opens the current folder in VS Code. If `code` isn't recognized, open VS Code manually and use "Open Folder."
 
## Step 3: Create a simple app file
 
In VS Code, create a file named `app.py`:
 
```python
print("Hello from my first Docker image!")
```
 
This is the app your container will run — kept intentionally trivial so we can focus on Docker itself.
 
## Step 4: Create a Dockerfile
 
Still in VS Code, create a new file literally named `Dockerfile` (no extension) in the same folder:
 
```dockerfile
FROM python:3.12-slim
COPY app.py /app.py
CMD ["python", "/app.py"]
```
 
Explanation line by line:
- `FROM python:3.12-slim` — the base image; a small Python environment we're building on top of
- `COPY app.py /app.py` — copies your local file into the image
- `CMD [...]` — the command that runs when a container starts from this image
## Step 5: Log in to Docker Hub from the terminal
 
Back in the Ubuntu terminal:
 
```bash
docker login
```
 
Enter your Docker Hub username and password (or an access token, which Docker Hub may prompt you to create instead of a password). This links your local Docker CLI to your Hub account.
 
## Step 6: Build the image
 
```bash
docker build -t yourusername/docker-demo:v1 .
```
 
Explanation:
- `docker build` — builds an image from the Dockerfile
- `-t yourusername/docker-demo:v1` — tags (names) the image; **replace `yourusername` with your actual Docker Hub username** — this is required for pushing later
- `.` — tells Docker to look for the Dockerfile in the current directory
## Step 7: Test the image locally
 
```bash
docker run yourusername/docker-demo:v1
```
 
You should see: `Hello from my first Docker image!` printed in your terminal. This confirms the image works before you publish it.
 
## Step 8: Push the image to Docker Hub
 
```bash
docker push yourusername/docker-demo:v1
```
 
This uploads your image to your public Docker Hub repository. Since you're logged in and the image name matches your username, Docker Hub knows where it belongs.
 
## Step 9: Verify it on Docker Hub
 
Go back to https://hub.docker.com, log in, and check **Repositories** — you should see `docker-demo` listed with tag `v1`.
 
## Step 10 (optional): Pull it somewhere else to prove it's public
 
```bash
docker pull yourusername/docker-demo:v1
```
 
Anyone in the world can now run this same command to get your image.
 
---
 
## Sanity checks
 
- `docker images` — see your local image list
- `docker ps -a` — see any containers you've run, including exited ones
Common places beginners get stuck: `docker login` (wrong credentials or 2FA/token issues), `docker build` (Dockerfile not found or typo in commands), and `docker push` (image name doesn't match your Docker Hub username).