# Deploy a Web App with Docker Using a Volume
 
A hands-on exercise: build a simple Flask web app with a form (name + email), push it to Docker Hub, then pull and run it using a Docker **volume** so submitted data survives even if the container is deleted.
 
## What we're building
 
A tiny web form (name + email) that appends each submission to a text file. That file lives in a **volume**, not inside the container — so you can delete the container entirely and the data stays.
 
## Step 1: Create the project folder
 
```bash
mkdir ~/docker-webapp-demo
cd ~/docker-webapp-demo
code .
```
 
## Step 2: Create the Flask app
 
In VS Code, create `app.py`:
 
```python
from flask import Flask, request, render_template_string
import os
 
app = Flask(__name__)
 
DATA_FILE = "/data/submissions.txt"
 
FORM_HTML = """
<h2>User Info Form</h2>
<form method="POST">
    Name: <input type="text" name="name"><br><br>
    Email: <input type="text" name="email"><br><br>
    <input type="submit" value="Submit">
</form>
<h3>Submitted so far:</h3>
<pre>{{ submissions }}</pre>
"""
 
@app.route("/", methods=["GET", "POST"])
def form():
    if request.method == "POST":
        name = request.form.get("name")
        email = request.form.get("email")
        with open(DATA_FILE, "a") as f:
            f.write(f"{name}, {email}\n")
 
    submissions = ""
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r") as f:
            submissions = f.read()
 
    return render_template_string(FORM_HTML, submissions=submissions)
 
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```
 
Key detail: `DATA_FILE = "/data/submissions.txt"` — this path lives inside a folder we'll mount as a **volume**, not baked into the image.
 
## Step 3: Create `requirements.txt`
 
```
flask
```
 
## Step 4: Create the Dockerfile
 
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app.py .
RUN mkdir /data
EXPOSE 5000
CMD ["python", "app.py"]
```
 
Explanation:
- `WORKDIR /app` — sets the working directory inside the image
- `RUN pip install -r requirements.txt` — installs Flask
- `RUN mkdir /data` — creates the folder our app writes to (we'll override this with a real volume at runtime)
- `EXPOSE 5000` — documents that the app listens on port 5000
## Step 5: Build the image
 
```bash
docker build -t yourusername/webapp-demo:v1 .
```
 
## Step 6: Create a volume
 
```bash
docker volume create webapp_data
```
 
This creates a named volume — storage that lives outside any single container, managed by Docker.
 
## Step 7: Run the container using the volume
 
```bash
docker run -d -p 5000:5000 -v webapp_data:/data --name webapp-demo yourusername/webapp-demo:v1
```
 
Explanation:
- `-d` — run in the background (detached)
- `-p 5000:5000` — map port 5000 on your Ubuntu machine to port 5000 in the container
- `-v webapp_data:/data` — mount the volume at `/data` inside the container, matching the path our app writes to
- `--name webapp-demo` — gives the container a friendly name
## Step 8: Test it in the browser
 
Open `http://localhost:5000` in your browser. Fill in the form and submit a few times — you'll see entries accumulate below the form.
 
## Step 9: Prove the volume persists data
 
```bash
docker stop webapp-demo
docker rm webapp-demo
```
 
The container is completely gone now. Run it again:
 
```bash
docker run -d -p 5000:5000 -v webapp_data:/data --name webapp-demo yourusername/webapp-demo:v1
```
 
Refresh `http://localhost:5000` — your old submissions are still there, because they were stored in the volume, not in the deleted container.
 
## Step 10: Push the image to Docker Hub
 
```bash
docker login
docker push yourusername/webapp-demo:v1
```
 
## Step 11: Simulate pulling it fresh (e.g. on another machine)
 
```bash
docker stop webapp-demo
docker rm webapp-demo
docker rmi yourusername/webapp-demo:v1
docker pull yourusername/webapp-demo:v1
docker run -d -p 5000:5000 -v webapp_data:/data --name webapp-demo yourusername/webapp-demo:v1
```
 
Even after removing the image entirely and pulling it fresh from Docker Hub, running it with the same volume name brings your old data right back — the image and the data are fully decoupled.
 
---
 
## Sanity checks
 
- `docker volume ls` — shows your volume
- `docker volume inspect webapp_data` — shows where it physically lives on disk
- `docker exec -it webapp-demo cat /data/submissions.txt` — peek at the raw file without opening the browser