# ClaimBot

AI-powered insurance claims platform for **First Notice of Loss (FNOL)**. Uses LLMs and a micro-frontend setup to handle claims from submission through agent review and admin oversight.

## Features

### Customer portal
- **AI-guided FNOL** — Conversational flow for reporting incidents, uploading photos, and providing details.
- **Dashboard** — View policies, claim status, and history.
- **Chat** — In-portal assistant for policy questions and form help.

### Celest (agent dashboard)
- **Claim queue** — New claims with AI risk scores and summaries.
- **Case management** — Review evidence, approve or reject claims.
- **Handoff** — Take over from the AI when needed.
- **Chat** — Direct messaging with policyholders.

### Admin
- **Analytics** — Claim volume, processing times, AI metrics.
- **Flow management** — Configure conversational flows.
- **LLM settings** — Prompts, model, and provider configuration.
- **Transcripts** — Searchable AI–user interaction history.

## Architecture

- **Backend** (`backend/`) — FastAPI, LangGraph, PostgreSQL, SQLAlchemy, WebSockets.
- **Frontend** (`frontend/`) — Three Vite + TypeScript + Zustand apps: `customer`, `celest`, `admin` (Recharts used in admin).

## Prerequisites

- Node.js 18+ and npm  
- Python 3.10+  
- PostgreSQL (running)  
- OpenAI API key (for LLM features)

## Setup

### 1. Database
Create a PostgreSQL database (e.g. `claimbot_db`) and ensure the server is running.

### 2. Backend
From the project root:
```bash
cd backend
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate
pip install -r requirements.txt
```
Copy and edit environment:
```bash
cp .env.example .env
```
Set at least `DATABASE_URL` and `OPENAI_API_KEY` in `.env`.

Apply migrations and seed (one demo customer, admin, and Celest user):
```bash
alembic upgrade head
python -m data.generator.fresh_start
```
Start the API:
```bash
uvicorn main:app --reload
```
API: `http://localhost:8000`

### 3. Frontend
Run each app from `frontend/` (ports may differ by machine):
```bash
cd frontend/customer && npm install && npm run dev   # e.g. :5173
cd frontend/celest  && npm install && npm run dev   # e.g. :5174
cd frontend/admin   && npm install && npm run dev   # e.g. :5175
```

---

## Default credentials

After running the seed script (`python -m data.generator.fresh_start`), use:

| Role | Email | Password |
|------|-------|----------|
| **Customer** | `john.smith@example.com` | `demo123` |
| **Celest (Agent)** | `celest@claimbot.demo` | `celest123` |
| **Admin** | `admin@claimbot.demo` | `admin123` |

## Contributing
Fork the repo, create a feature branch, commit, push, and open a pull request.

## License
MIT — see the `LICENSE` file.
