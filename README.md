# Atlas

Atlas is a personal assistant running entirely on your local machine using Ollama. It reads your email, manages your calendar, controls your GitHub, and acts on your behalf.

## How to Download & Use Atlas

### Step 1: Download
1. Navigate to the [Releases](../../releases) tab on this GitHub repository.
2. Download the latest installer for your operating system (e.g., `Atlas Setup.exe` for Windows, `.dmg` for Mac).
3. Double-click to install and launch Atlas.

### Step 2: Onboard
1. The first time you launch Atlas, it will verify your system.
2. **If you do not have an AI engine installed**, a wizard will pop up and guide you through downloading **Ollama** in one click.
3. Once Ollama is running in the background, Atlas will instantly connect to it.

### Step 3: Connect
1. Log into Atlas using your email.
2. Open the **Settings** menu.
3. You will see colored icons for integrations like **Gmail**, **Notion**, and **GitHub**. Click them to authenticate.

---

## 🐳 Running Atlas with Docker Compose

You can spin up the complete Atlas application stack (Frontend, Backend, PostgreSQL, Redis, Qdrant, Neo4j, and Ollama) using Docker Compose:

```bash
# 1. Clone the repository
git clone https://github.com/gagan-devv/Atlas.git
cd Atlas

# 2. Copy the sample environment file
cp .env.example .env

# 3. Start all services in detached mode
docker compose up -d --build
```

### Accessing Services
- **Next.js Web Frontend**: [http://localhost:3000](http://localhost:3000)
- **FastAPI Backend API**: [http://localhost:8000/docs](http://localhost:8000/docs)
- **Neo4j Browser**: [http://localhost:7474](http://localhost:7474) (Auth: `neo4j` / `password`)
- **Qdrant Vector DB**: [http://localhost:6333](http://localhost:6333)
- **Ollama AI Engine**: [http://localhost:11434](http://localhost:11434)


