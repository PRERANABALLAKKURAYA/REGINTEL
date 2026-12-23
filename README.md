# Pharmaceutical Regulatory Intelligence Platform

A centralized SaaS platform for tracking, summarizing, and querying global pharmaceutical regulatory updates from authorities such as the FDA, CDSCO, and EMA.

## Features

- **Data aggregation** from multiple regulatory authorities.
- **AI-powered summaries** with Beginner, Professional, and Legal modes.
- **RAG chatbot** for questions about regulatory updates.
- **Smart notifications** based on user preferences.
- **Gamification** with badges for staying updated.

## Tech Stack

- **Backend:** FastAPI, SQLAlchemy, PostgreSQL (Docker) or SQLite (local default)
- **Frontend:** Next.js (App Router), Tailwind CSS
- **AI:** Groq API, FastEmbed
- **Deployment:** Docker Compose with nginx

## Prerequisites

- Docker Desktop with Docker Compose, for the recommended setup
- Python 3.11 or later and Node.js 20 or later, for local development

## Quick Start with Docker

From the repository root, build and start the services:

```bash
docker compose up --build
```

Open the application at [http://localhost:9090](http://localhost:9090). Docker exposes nginx on host port **9090**; the frontend and backend run behind it. The API is available under `/api/`, and the FastAPI documentation is at [http://localhost:9090/docs](http://localhost:9090/docs). PostgreSQL is available only to the other Docker services and is not published on a host port.

To stop the services, run:

```bash
docker compose down
```

## Local Development

Run the backend and frontend in separate terminals.

### Backend

On Windows PowerShell:

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

On macOS or Linux:

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The backend defaults to a local SQLite database at `backend/reg_db.sqlite3`. Set `GROQ_API_KEY` in `backend/.env` to enable AI features.

### Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

The Next.js development server listens on port **9090**. Set `NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1` in `frontend/.env.local` so the frontend connects directly to the local backend.

Local URLs:

- Frontend: [http://localhost:9090](http://localhost:9090)
- Backend API: [http://localhost:8000/api/v1](http://localhost:8000/api/v1)
- Backend API docs: [http://localhost:8000/docs](http://localhost:8000/docs)

## Project Structure

```text
backend/
  app/
    api/        # API routes
    core/       # Configuration and security
    db/         # Database setup and sessions
    models/     # SQLAlchemy models
    schemas/    # Pydantic schemas
    services/   # AI, RAG, and notification logic
    scrapers/   # Regulatory data ingestion
frontend/
  src/
    app/        # Next.js pages and routes
    components/ # Shared React components
nginx/          # Reverse-proxy configuration
```

## Legal Disclaimer

This platform is an independent regulatory intelligence tool and is not affiliated with any regulatory authority.
