# Exercise: Multi-Container App with Docker & Docker Compose
 
## Goal
 
Build a small full-stack app with **separate Dockerfiles** for frontend and backend, then wire them together with **Docker Compose**. By the end, you'll have a frontend, a backend API, and a database all running as separate containers that can talk to each other.
 
**Time estimate:** 45–60 minutes
**Prerequisites:** Docker Desktop (or Docker Engine + Compose plugin) installed, basic command line familiarity
 
---
 
## Part 1 — Scaffold the project
 
Create this folder structure:
 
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
    └── index.html
```
 
**Task 1.1:** Create the folders above.
 
**Task 1.2:** In `backend/server.js`, write a tiny Node HTTP server that responds to `GET /api/hello` with JSON like `{ "message": "Hello from the backend!" }`. Use plain `http` module or Express — your choice.
 
**Task 1.3:** In `backend/package.json`, add a `start` script that runs your server, and list any dependencies (e.g. `express`) if you used them.
 
**Task 1.4:** In `frontend/index.html`, write a page with a button. When clicked, it should `fetch()` the backend's `/api/hello` endpoint and display the result on the page.
 
> 💡 Don't worry about making this pretty — the point of this exercise is the Docker setup, not the app itself.
 
---
 
## Part 2 — Write the Dockerfiles
 
**Task 2.1:** Write `backend/Dockerfile` that:
- Uses a Node base image
- Copies `package.json` first and runs `npm install` (before copying the rest of the code — think about *why* this order matters for build caching)
- Copies the rest of the source
- Exposes the port your server listens on
- Runs `npm start` as the container command
**Task 2.2:** Write `frontend/Dockerfile` that serves `index.html` using **nginx**. You'll need to:
- Use the `nginx:alpine` base image
- Copy `index.html` into `/usr/share/nginx/html`
- Expose port 80
**Checkpoint:** Build each image manually to confirm they work before moving to Compose:
```bash
docker build -t exercise-backend ./backend
docker build -t exercise-frontend ./frontend
```
 
---
 
## Part 3 — Write docker-compose.yml
 
**Task 3.1:** Write a `docker-compose.yml` with two services, `backend` and `frontend`, each pointing at its own `build.context`.
 
**Task 3.2:** Map ports so you can reach:
- The backend at `http://localhost:5000`
- The frontend at `http://localhost:3000`
**Task 3.3:** Run everything:
```bash
docker compose up --build
```
 
Open `http://localhost:3000`, click your button, and confirm the frontend successfully calls the backend.
 
> ⚠️ **Common gotcha:** if your frontend JS calls the backend using a Docker service name (like `http://backend:5000`), it will fail — because that fetch runs in the *browser*, which isn't on the Docker network. From the browser, you need `http://localhost:5000`. Service names only work for *container-to-container* traffic (e.g. backend-to-database).
 
---
 
## Part 4 — Add a database
 
**Task 4.1:** Add a third service to `docker-compose.yml` using the `postgres:16-alpine` image. Set environment variables for user, password, and database name.
 
**Task 4.2:** Add a named `volume` so your database data survives `docker compose down`.
 
**Task 4.3:** In `docker-compose.yml`, make sure `backend` and `db` share a network (or rely on Compose's default network — all services in one file share one automatically).
 
**Task 4.4:** Update your backend's `/api/hello` route to instead query the database — even something trivial like `SELECT NOW()` — and return the result. Connect to the DB using the **service name** (e.g. `db`) as the host, not `localhost`.
 
**Checkpoint:** Run `docker compose up --build` again. The backend should now successfully reach Postgres using the service name.
 
---
 
## Part 5 — Stretch goals (pick any)
 
1. **Healthchecks:** Add a `healthcheck` to the `db` service and use `depends_on: condition: service_healthy` on the backend, so it waits for Postgres to actually be ready — not just started.
2. **Environment files:** Move your hardcoded credentials into a `.env` file and reference them in `docker-compose.yml` with `${VARIABLE_NAME}`.
3. **Multi-stage build:** Convert the frontend Dockerfile into a multi-stage build — one stage to `npm run build` a real frontend framework (Vite/React), and a second, smaller `nginx` stage that only copies the built output.
4. **Rebuild one service:** Practice `docker compose build backend` followed by `docker compose up -d` to redeploy just the backend without restarting everything.
5. **Logs & debugging:** Use `docker compose logs -f backend` to tail backend logs, and `docker compose exec backend sh` to open a shell inside the running container.
---
 
## Self-check questions
 
Answer these in your own words before checking solutions:
 
1. Why do we `COPY package.json` and run `npm install` *before* `COPY . .` in a Dockerfile?
2. Why can the backend reach the database using the hostname `db`, but the browser can't reach the backend using the hostname `backend`?
3. What's the difference between `EXPOSE` in a Dockerfile and the `ports:` mapping in `docker-compose.yml`?
4. If you change your backend's source code, do you need to rebuild the frontend image too? Why or why not?
5. What happens to your Postgres data if you run `docker compose down` vs. `docker compose down -v`?
---
 
## Solution notes (self-grade)
 
<details>
<summary>Click to expand hints</summary>
- **Q1:** Docker caches layers. If dependencies rarely change but code changes often, copying `package.json` first means `npm install` only reruns when dependencies actually change — not on every code edit.
- **Q2:** Docker's internal DNS (service names) only resolves *inside* the Docker network, between containers. Your browser runs on your host machine, outside that network, so it must use `localhost` + the mapped port.
- **Q3:** `EXPOSE` is documentation/metadata — it doesn't actually publish a port to your host. `ports:` in Compose is what actually maps a container port to a host port you can reach.
- **Q4:** No — they're independent images built from independent contexts. Only `docker compose build backend` (or a full rebuild) is needed.
- **Q5:** `down` stops and removes containers/networks but keeps volumes (data persists). `down -v` also removes volumes — your database data is gone.
</details>