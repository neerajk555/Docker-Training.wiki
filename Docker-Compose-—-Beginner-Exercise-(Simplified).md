# Docker Compose — Beginner Exercise (Simplified)
 
**Goal:** Build a tiny Node.js web app, run it inside a container defined by `docker-compose.yml`, and see it in your browser.
 
---
 
## Step 1: Open VS Code and create your project folder
 
1. Open VS Code.
2. `File → Open Folder` → create a new folder called `my-app`.
3. Open the built-in terminal: `Terminal → New Terminal`.
## Step 2: Create the app files
 
In VS Code's Explorer panel (left sidebar), right-click inside the `my-app` folder and choose **New File** twice, to create:
 
**`app.js`**
```javascript
const express = require('express');
const app = express();
 
app.get('/', (req, res) => {
  res.send('Hello from Docker Compose!');
});
 
app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```
 
**`package.json`**
```json
{
  "name": "my-app",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.17.1"
  },
  "scripts": {
    "start": "node app.js"
  }
}
```
 
This is just a normal Node.js app — nothing Docker-specific yet. It starts a web server on port 3000 that says hello.
 
## Step 3: Create `docker-compose.yml`
 
Create one more file in the same folder, named exactly **`docker-compose.yml`**:
 
```yaml
version: '3.8'
 
services:
  web:
    image: node:16-alpine
    container_name: my-app
    ports:
      - "3000:3000"
    volumes:
      - ./:/app
    working_dir: /app
    command: sh -c "npm install && npm start"
```
 
**What each line does:**
 
| Line | Meaning |
|---|---|
| `image: node:16-alpine` | Use a lightweight pre-built Node.js image instead of building your own |
| `container_name: my-app` | Name the container so it's easy to find with `docker ps` |
| `ports: "3000:3000"` | Map your computer's port 3000 to the container's port 3000 |
| `volumes: ./:/app` | Share your current folder into the container's `/app` folder, so the container sees your `app.js` |
| `working_dir: /app` | Run commands from inside `/app` |
| `command:` | What to run when the container starts — install dependencies, then start the server |
 
Your folder should now look like this in VS Code's Explorer:
 
```
my-app/
├── app.js
├── package.json
└── docker-compose.yml
```
 
## Step 4: Run it
 
Back in the VS Code terminal:
 
```bash
docker compose up
```
 
(Older Docker installs may need `docker-compose up` with a hyphen — same thing.)
 
You'll see it pull the `node:16-alpine` image, install Express, then print:
 
```
Server running on port 3000
```
 
## Step 5: Test it
 
Open your browser to:
 
```
http://localhost:3000
```
 
You should see:
 
```
Hello from Docker Compose!
```
 
## Step 6: Shut it down
 
Back in the terminal, press `Ctrl+C` to stop, then run:
 
```bash
docker compose down
```
 
This removes the container and its network cleanly.
 
---
 
## Why this exercise matters
 
- You never manually ran `docker run` with a long list of flags — one file (`docker-compose.yml`) described the whole setup.
- The `volumes` mapping meant you could edit `app.js` in VS Code and just restart the container to see changes — no rebuilding an image.
- This is the minimal building block. A "3-container" setup (web + a Postgres database + a Redis cache) is the exact same idea, just with two more `services:` blocks added, each with its own `image`, and using `depends_on` so the web service waits for the others to start.