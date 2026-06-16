# 🐳 Multi-Container DevOps Application

A complete production-style web application running on Docker Compose with three services: a custom nginx web server, PostgreSQL database, and Redis cache.

Built as part of my 60-day DevOps learning journey.

## 🏗️ Architecture

\`\`\`
┌─────────────────────┐
│  Browser :8080      │
└──────────┬──────────┘
           │
   ┌───────▼────────┐
   │  web (nginx)   │  Custom image, serves HTML
   └───────┬────────┘
           │
   ┌───────┴────────────┐
   │                    │
┌──▼──────┐       ┌────▼──────┐
│  db     │       │  cache    │
│postgres │       │  redis    │
└─────────┘       └───────────┘
\`\`\`

## 🛠️ Technologies

- **Docker** — Containerization
- **Docker Compose** — Multi-container orchestration
- **nginx:alpine** — Lightweight web server (~22MB)
- **PostgreSQL 16** — Relational database
- **Redis 7** — In-memory cache

## ✨ Features

- ✅ Custom Dockerfile for the web service
- ✅ Multi-container orchestration via Compose
- ✅ Persistent data with named volumes
- ✅ Service-to-service networking via Compose DNS
- ✅ Environment variable configuration (no hardcoded secrets)
- ✅ Auto-restart policy on container failure
- ✅ Optimized image (nginx:alpine, redis:alpine)
- ✅ Pinned versions for reproducibility

## 🚀 How To Run

### Prerequisites
- Docker installed
- Docker Compose installed

### Start the stack
\`\`\`bash
docker-compose up -d
\`\`\`

### Access the web app
Open your browser to: http://localhost:8080

### View running containers
\`\`\`bash
docker-compose ps
\`\`\`

### View logs
\`\`\`bash
docker-compose logs -f
\`\`\`

### Stop everything
\`\`\`bash
docker-compose down
\`\`\`

### Stop AND remove volumes (full reset)
\`\`\`bash
docker-compose down -v
\`\`\`

## 📁 Project Structure

\`\`\`
multi-container-app/
├── docker-compose.yml      # Orchestration config
├── README.md               # This file
├── .dockerignore
├── .gitignore
└── web/
    ├── Dockerfile          # Custom nginx image
    └── index.html          # Web page
\`\`\`

## 📚 Skills Demonstrated

This project demonstrates Docker fundamentals required for DevOps roles:

- Writing Dockerfiles
- Building and tagging custom images
- Multi-service architecture with Compose
- Volume persistence
- Network isolation between services
- Environment-based configuration
- Image optimization (alpine bases)

## 👤 Author

**Prasuna Sapkota**
- GitHub: [@PrasunaSapkota](https://github.com/PrasunaSapkota)

## 📅 Built During

Day 28 of my 60-day DevOps learning plan (Week 4 — Docker mastery).
