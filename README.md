# IncidentMind AI — Persistent-Memory Incident Intelligence

> Every incident should make the next response better.

**Hackathon:** HackWithHyderabad 4.0  
**Adaptation maintainer/contributor:** Revanth Srivas Chavala  
**Source lineage:** Adapted from the upstream IncidentMind project by MANISHGOOD. Read [CREDITS.md](CREDITS.md) before publishing or submitting.

IncidentMind AI combines a Groq-powered incident investigation agent, Hindsight persistent organizational memory, operational runbooks, synthetic log evidence, and engineer-approved resolution capture.

## Features
- Step-by-step AI incident investigation streamed to the dashboard.
- Recall of similar incidents and historical resolutions through Hindsight.
- Engineer-approved resolution retention; the agent does not execute production changes.
- Paired memory-on / memory-off investigation effort metrics.
- **Service Reliability Insights:** service-level incident totals, active/resolved/high-critical counts, average resolution duration, and repeat-incident signals.
- **Incident search and filters:** search reference, title, service, and alert text; filter by severity and status.
- **Postmortem export:** download a Markdown report based on recorded incident facts and investigation events.

## Architecture
```text
React + TypeScript dashboard -> FastAPI REST/SSE -> Groq investigation agent
                                             |-> Hindsight persistent memory
                                             |-> PostgreSQL / SQLite
                                             |-> Synthetic logs and runbooks
```

## Stack
React 18, Vite, TypeScript, Tailwind CSS, Python, FastAPI, SQLAlchemy, Pydantic, Groq-compatible function calling, Hindsight, PostgreSQL/SQLite, Docker Compose.

## Run locally (Windows PowerShell)
Prerequisites: Python 3.10+, Node.js 18+, Git. Docker Desktop is optional.
```powershell
Copy-Item .env.example .env
# Add your own GROQ_API_KEY to .env
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
# Optional: docker compose up -d
uvicorn backend.main:app --reload --port 8000
# In another terminal
cd frontend
npm install
npm run dev
```
Open http://localhost:5173. API docs: http://localhost:8000/docs. Without Docker/Hindsight, the app can still run with SQLite, but persistent-memory functions require Hindsight to be reachable.

## Demo walkthrough
1. Start backend and frontend.
2. Reset demo data and investigate a sample alert.
3. Seed Hindsight memory and investigate the same alert again.
4. Resolve the incident as an engineer.
5. Review Service Reliability Insights and filter incidents.
6. Open an incident and choose **Export postmortem**.

## Verification
```powershell
python -m pytest tests/ -q
cd frontend
npm run build
```
Run these checks locally and report the actual results; do not claim success unless the commands pass.

## Safety and limitations
- Agent actions are recommendations only; an engineer approves resolutions.
- Reliability insights are descriptive aggregates, not SLO calculations or automatic diagnoses.
- Postmortems include recorded fields only; review before external distribution.
- Bundled incident records and logs are synthetic.
- Keep credentials in `.env`; never commit secrets.

## Attribution
This is an adaptation, not a claim of sole authorship. See [CREDITS.md](CREDITS.md) for upstream attribution and reuse considerations.
