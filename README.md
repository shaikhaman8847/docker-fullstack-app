# 🐳 Docker Full-Stack App — React + Node.js

A full-stack web application containerized with Docker, featuring a React frontend served by Nginx and a Node.js/Express backend, orchestrated with Docker Compose.

> Built as part of my DevOps portfolio to demonstrate Docker containerization skills.

---

## 📸 Preview

- **Frontend:** React app served via Nginx on port 3000
- **Backend:** Node.js/Express REST API on port 5000
- **Message:** Frontend fetches and displays a message from the backend API

---

## 🏗️ Architecture

Browser
│
▼
┌─────────────────┐         ┌─────────────────┐
│   React (Nginx) │ ──────▶ │  Node.js/Express│
│   Port 3000     │  fetch  │  Port 5000      │
└─────────────────┘         └─────────────────┘
│                           │
└─────────────────────────--┘
Docker Network
(docker-project_mynetwork)
---

## 🛠️ Tech Stack

| Layer      | Technology         |
|------------|--------------------|
| Frontend   | React.js           |
| Server     | Nginx (Alpine)     |
| Backend    | Node.js + Express  |
| Container  | Docker             |
| Orchestration | Docker Compose  |
| OS         | Ubuntu (WSL2)      |

---

## 📁 Project Structure
DOCKER-PROJECT/
├── docker-compose.yml        # Orchestrates all containers
├── README.md
├── backend/
│   ├── Dockerfile            # Node.js container config
│   ├── .dockerignore         # Excludes node_modules from build
│   ├── index.js              # Express server
│   ├── package.json
│   └── package-lock.json
└── frontend/
├── Dockerfile            # Multi-stage build (Node → Nginx)
├── .dockerignore
├── public/
└── src/
├── App.js            # Fetches message from backend
└── index.js

---

## ⚙️ Prerequisites

Before running this project, make sure you have:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running
- WSL2 with Ubuntu (for Windows users)
- Git

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/DOCKER-PROJECT.git
cd DOCKER-PROJECT
```

### 2. Build and start containers
```bash
docker-compose up --build
```

### 3. Open in browser

| Service   | URL                          |
|-----------|------------------------------|
| Frontend  | http://localhost:3000        |
| Backend   | http://localhost:5000/api/hello |

### 4. Stop containers
```bash
# Press Ctrl+C in the terminal, then:
docker-compose down
```

---

## 🐋 Docker Details

### Multi-Stage Frontend Build
The frontend uses a **multi-stage Dockerfile** to keep the final image small:
- **Stage 1:** Node.js builds the React app into static files
- **Stage 2:** Nginx serves only the built static files

This means Node.js is NOT included in the final image, making it much lighter.

### Docker Compose Networking
Both containers share a custom bridge network (`mynetwork`), allowing them to communicate with each other internally.

---

## 🔥 Troubleshooting — Real Errors We Faced

These are real errors encountered during development and how we fixed them.

### ❌ Error 1 — Permission Denied Creating Files in VSCode
Unable to write file 'vscode-remote://wsl+ubuntu/home/shaikh/DOCKER-PROJECT/backend/index.js'
(NoPermissions (FileSystemError): Error: EACCES: permission denied)
**Cause:** Files were owned by `root` instead of the current user.

**Fix:**
```bash
sudo chown -R $USER:$USER ~/DOCKER-PROJECT
```

---

### ❌ Error 2 — chown Cannot Access /root/DOCKER-PROJECT
chown: cannot access '/root/DOCKER-PROJECT': No such file or directory
**Cause:** Command was run as `root` user. The project lives in `/home/shaikh/`, not `/root/`.

**Fix:** Exit root and switch back to your user:
```bash
exit
whoami  # should say your username, not root
sudo chown -R $USER:$USER ~/DOCKER-PROJECT
```

---

### ❌ Error 3 — docker compose: unknown command
docker: unknown command: docker compose
**Cause:** Older version of Docker installed uses hyphenated syntax.

**Fix:** Use `docker-compose` instead of `docker compose`:
```bash
docker-compose up --build
```

---

### ❌ Error 4 — Docker Permission Denied (Cannot Connect to Daemon)
PermissionError: [Errno 13] Permission denied
docker.errors.DockerException: Error while fetching server API version
**Cause:** Your Linux user was not in the `docker` group.

**Fix:**
```bash
sudo usermod -aG docker $USER
newgrp docker
```

---

### ❌ Error 5 — Nested .git Folder in Frontend
**Cause:** `create-react-app` automatically initializes a git repo inside the frontend folder, which conflicts with the root project git repo.

**Fix:**
```bash
rm -rf ~/DOCKER-PROJECT/frontend/.git
```

---

### ❌ Error 6 — docker-compose.yml Saved in Wrong Folder
**Cause:** `docker-compose.yml` was accidentally saved inside `frontend/` instead of the project root.

**Fix:**
```bash
mv ~/DOCKER-PROJECT/frontend/docker-compose.yml ~/DOCKER-PROJECT/docker-compose.yml
```

---

## 📚 What I Learned

- How to write a `Dockerfile` for Node.js and React
- How multi-stage Docker builds reduce image size
- How Docker Compose connects multiple containers
- How Docker networking works (bridge network)
- How to fix common WSL + Docker permission issues
- How `.dockerignore` speeds up builds

---

## 🔮 Next Steps (Coming Soon)

- [ ] Add GitHub Actions CI/CD pipeline
- [ ] Push Docker images to Docker Hub
- [ ] Add MongoDB container with Docker Compose
- [ ] Deploy to AWS EC2

---

## 👤 Author

**Shaikh** — DevOps Portfolio Project


