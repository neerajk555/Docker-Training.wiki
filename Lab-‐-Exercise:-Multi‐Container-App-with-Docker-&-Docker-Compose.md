# Walkthrough: Multi-Container App with Docker & Docker Compose
 
This is a guided, fully-solved walkthrough. Every file's complete contents are given — just create each file in VS Code and paste in the code shown. By the end you'll have a Vite frontend and a Node backend running in separate containers, built and started entirely through Docker Compose.
 
**Time estimate:** 30–40 minutes
**Tools:** VS Code, Docker Desktop (or Docker Engine + Compose plugin)
 
Check Docker is ready before starting:
```bash
docker compose version
```
 
---
 
## Step 1: Create the project folder
 
Open a terminal (VS Code's integrated terminal is fine: **Terminal → New Terminal**) and run:
 
```bash
mkdir -p exercise-app/backend exercise-app/frontend
cd exercise-app
code .
```
 
`code .` opens the folder in VS Code. You should now see an empty `backend` folder and an empty `frontend` folder in the Explorer sidebar on the left.
 
Final structure you're building toward:
 
```
exercise-app/
├── docker-compose.yml
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
└── frontend/
    ├── Dockerfile
    ├── package.json
    ├── vite.config.js
    └── index.html
    └── src/
        └── main.js
```
 
---
 
## Step 2: Create the backend files
 
### 2.1 — `backend/package.json`
 
In VS Code's Explorer, right-click the `backend` folder → **New File** → name it `package.json`. Paste:
 
```json
{
  "name": "exercise-backend",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^4.19.2",
    "cors": "^2.8.5"
  }
}
```
 
`cors` is included because the frontend (port 5173) and backend (port 3000) are different origins — without CORS enabled, the browser will block the fetch.
 
### 2.2 — `backend/server.js`
 
Right-click `backend` → **New File** → `server.js`. Paste:
 
```js
const express = require('express');
const cors = require('cors');
 
const app = express();
const PORT = process.env.PORT || 3000;
 
app.use(cors());
 
app.get('/api/hello', (req, res) => {
  res.json({ message: 'Hello from the backend!' });
});
 
app.listen(PORT, '0.0.0.0', () => {
  console.log(`Backend listening on port ${PORT}`);
});
```
 
Note `'0.0.0.0'` as the listen host — this is required inside a container. If you listen on `localhost` only, Docker's port mapping can't reach the server from outside the container.
 
### 2.3 — `backend/Dockerfile`
 
Right-click `backend` → **New File** → `Dockerfile` (no extension). Paste:
 
```dockerfile
FROM node:20-alpine
 
WORKDIR /app
 
COPY package*.json ./
RUN npm install
 
COPY . .
 
EXPOSE 3000
 
CMD ["npm", "start"]
```
 
---
 
## Step 3: Create the frontend files
 
### 3.1 — `frontend/package.json`
 
Right-click `frontend` → **New File** → `package.json`. Paste:
 
```json
{
  "name": "exercise-frontend",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite --host"
  },
  "devDependencies": {
    "vite": "^5.4.0"
  }
}
```
 
`--host` here is the Vite CLI equivalent of binding to `0.0.0.0` — same reason as the backend: without it, the dev server only listens inside the container and Docker's port mapping can't reach it.
 
### 3.2 — `frontend/vite.config.js`
 
Right-click `frontend` → **New File** → `vite.config.js`. Paste:
 
```js
export default {
  server: {
    host: '0.0.0.0',
    port: 5173,
    strictPort: true
  }
};
```
 
### 3.3 — `frontend/index.html`
 
Right-click `frontend` → **New File** → `index.html`. Paste:
 
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Exercise Frontend</title>
</head>
<body>
  <h1>Docker Compose Exercise</h1>
  <button id="callBackend">Call Backend</button>
  <p id="result"></p>
 
  <script type="module" src="/src/main.js"></script>
</body>
</html>
```
 
### 3.4 — `frontend/src/main.js`
 
Right-click `frontend` → **New Folder** → `src`. Right-click `src` → **New File** → `main.js`. Paste:
 
```js
document.getElementById('callBackend').addEventListener('click', async () => {
  const resultEl = document.getElementById('result');
  resultEl.textContent = 'Loading...';
 
  try {
    const response = await fetch('http://localhost:3000/api/hello');
    const data = await response.json();
    resultEl.textContent = data.message;
  } catch (err) {
    resultEl.textContent = `Error: ${err.message}`;
  }
});
```
 
Note the URL is `http://localhost:3000` — the browser runs on your host machine, not inside Docker's network, so it must use `localhost` plus the mapped port, never the Compose service name.
 
### 3.5 — `frontend/Dockerfile`
 
Right-click `frontend` → **New File** → `Dockerfile`. Paste:
 
```dockerfile
FROM node:20-alpine
 
WORKDIR /app
 
COPY package*.json ./
RUN npm install
 
COPY . .
 
EXPOSE 5173
 
CMD ["npm", "run", "dev"]
```
 
---
 
## Step 4: Create docker-compose.yml
 
Right-click the root `exercise-app` folder (not inside `backend` or `frontend`) → **New File** → `docker-compose.yml`. Paste:
 
```yaml
services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "5173:5173"
    depends_on:
      - backend
 
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
```
 
Your final file tree should now match the structure shown in Step 1.
 
---
 
## Step 5: Build and run everything
 
In the VS Code terminal, from the `exercise-app` root:
 
```bash
docker compose up --build
```
 
`--build` tells Compose to build both images from their Dockerfiles before starting containers — this is the only "build" command you need; there's no separate `docker build` step.
 
Watch the terminal output — you should see npm install logs for both `frontend` and `backend` scroll by, followed by both services logging that they're listening.
 
---
 
## Step 6: Verify it works
 
1. Open `http://localhost:3000/api/hello` in a browser → you should see:
```json
   {"message":"Hello from the backend!"}
```
2. Open `http://localhost:5173` → you should see the page with the "Call Backend" button.
3. Click the button → it should display **"Hello from the backend!"** on the page.
If the button click fails, open the browser's dev tools console (F12) and read the actual error before changing anything — it will usually say exactly what's wrong (wrong port, CORS, or the backend container not running).
 
---
 
## Step 7: Shut it down
 
In the terminal, press `Ctrl+C` to stop the running containers, then:
 
```bash
docker compose down
```
 
Confirm nothing is left running:
 
```bash
docker ps
```
 
---
 
## Step 8: Practice rebuilding through Compose
 
Open `backend/server.js` in VS Code and change the message string to something else, e.g. `'Hello from the UPDATED backend!'`. Save the file.
 
Rebuild and restart:
 
```bash
docker compose up --build
```
 
Refresh `http://localhost:5173`, click the button again, and confirm the new message appears.
 
To rebuild only the backend (faster, since the frontend hasn't changed):
 
```bash
docker compose build backend
docker compose up -d
```
 
---
 
## Reference: what each part does
 
| File | Purpose |
|---|---|
| `backend/Dockerfile` | Builds the backend image: Node base, installs deps, copies code, runs `npm start` |
| `frontend/Dockerfile` | Builds the frontend image: Node base, installs deps, copies code, runs `npm run dev` (Vite) |
| `docker-compose.yml` | Defines both services, tells Compose where each Dockerfile/context is, and maps host ports to container ports |
| `vite.config.js` | Forces Vite to bind to `0.0.0.0` so the container's port mapping can reach it |
| `server.js`'s `'0.0.0.0'` listen | Same reason, for the Express server |
| `cors` middleware | Lets the browser (on `localhost:5173`) call the backend (on `localhost:3000`) — different ports count as different origins |
 
**Key command reference:**
 
```bash
docker compose up --build     # build (if needed) and start everything, logs in foreground
docker compose up --build -d  # same, but detached (runs in background)
docker compose build backend  # rebuild just one service's image
docker compose logs -f backend # tail one service's logs
docker compose exec backend sh # open a shell inside the running backend container
docker compose down           # stop and remove containers + network
docker compose down -v        # also remove volumes (irrelevant here, no db yet)
```
 
---
 
## Optional next step: add a database
 
If you want to extend this, add a `db` service using `postgres:16-alpine`, give it a named volume, and point the backend at it using `DB_HOST=db` (the Compose service name — this works for container-to-container traffic, unlike the browser calls above). Ask if you'd like this version fully written out too.