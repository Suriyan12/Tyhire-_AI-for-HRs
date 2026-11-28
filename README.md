# TyHire — AI for HRs

An **AI-assisted hiring platform** in two halves:

1. **Resume screening (ATS)** — upload resumes (single, or campus ZIP/CSV bulk), auto-parse, dedupe, apply hard knockout rules, AI-score against a job, and bucket candidates into **approved / review / declined**. Includes an **L1 HR phone-screening** flow (upload a screening-call recording → transcript + scored evaluation).
2. **Proctored interviews (integrity)** — browser-to-browser video interviews with identity verification, screen share, in-browser proctoring signals (tab switches, gaze, second face, virtual camera, teleprompter reading, etc.), **live AI answer evaluation** for the interviewer, and a post-interview **consolidated scorecard**.

> **Design philosophy:** AI "soft" signals (interview score, facial affect, voice tone, integrity flags, identity match) are **human-review aids, never automated pass/fail**. Nothing auto-rejects a candidate — everything is fused server-side and surfaced to a human reviewer, with anti-bias caveats in the prompts.

---

## Tech stack

| Layer | Stack |
|---|---|
| **Frontend** | Next.js 16 (App Router, Turbopack), React 19, Tailwind v4, `@mediapipe/tasks-vision` (in-browser face/gaze), optional LiveKit client |
| **Backend** | FastAPI (Python 3.11), SQLAlchemy 2, Pydantic 2, OpenAI API, ffmpeg/ffprobe for media |
| **Database** | PostgreSQL 16 (JSONB-heavy); SQLite fallback in code |
| **Realtime** | Hand-rolled WebRTC (RTCPeerConnection + WebSocket signaling) or LiveKit; **coturn** TURN relay fallback |
| **Infra** | `docker-compose.yml` runs postgres + coturn + backend + frontend |

### Architecture

```
┌─────────────┐   cookie (HR) / token (candidate+interviewer)   ┌──────────────┐
│  Frontend   │ ──────────────  HTTPS / WS  ──────────────────▶ │   Backend    │
│ Next.js 16  │ ◀──────── WebRTC signaling (WS) ───────────────  │  FastAPI     │
└─────────────┘                                                  └──────┬───────┘
      ▲   browser-to-browser WebRTC media (P2P, coturn fallback)        │
   candidate ◀────────── coturn (TURN relay) ──────────▶ interviewer  PostgreSQL 16
```

---

## Getting started

### Prerequisites
- Docker Desktop (Compose v2)
- An OpenAI API key

### 1. Configure the environment
Create a root `.env` (it is gitignored and is the single source of truth Docker Compose reads):

```env
OPENAI_API_KEY=sk-...
SESSION_SECRET=<openssl rand -hex 32>     # signs the HR session cookie
TURN_SECRET=<openssl rand -hex 32>        # must match coturn's static-auth-secret
# First-run bootstrap admin (optional; unset once real HR accounts exist):
INITIAL_ADMIN_EMAIL=admin@tyhire.local
INITIAL_ADMIN_PASSWORD=change-me
```

### 2. Run everything
```bash
docker compose up -d
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000/api/v1 (health: `/health`) |
| PostgreSQL | localhost:5442 (user/db `hr_tool`) |

> **Note:** `docker compose restart` does **not** re-interpolate `${OPENAI_API_KEY}`. After changing the key in `.env`, use `docker compose up -d --force-recreate backend`.

### 3. Run the backend tests
Test-only deps aren't in the image; install them, then run against the dedicated `tyhire_test` database (never the app DB):

```bash
docker compose exec backend sh -c "pip install -r requirements-dev.txt && python -m pytest tests -q"
```

---

## Authentication model

Three separate schemes:

| Who | Mechanism |
|---|---|
| **HR users** | Signed `hr_session` cookie (HMAC-SHA256 via `SESSION_SECRET`, 7-day TTL, re-checked against the DB every request). Google/Microsoft OAuth logs in **existing** HR users only. |
| **Candidate** | `X-Interview-Token` header = the session's `join_token` (constant-time compare) |
| **Interviewer** | `X-Interviewer-Token` header = the session's `interviewer_join_token` (a separate secret) |

Response schemas are role-specific so no role ever receives another role's token or the other side's private data.

---

## Repository layout

```
tyhire/
├─ backend/
│  ├─ app/
│  │  ├─ api/v1/     # routers: auth, oauth, jobs, candidates, interviews, signaling, l1_screening
│  │  ├─ core/       # config.py (settings/env), logging.py
│  │  ├─ db/         # engine, SessionLocal, Base, get_db
│  │  ├─ models/     # SQLAlchemy models
│  │  ├─ schemas/    # Pydantic request/response schemas
│  │  ├─ services/   # business logic (scoring, transcription, integrity, reports, …)
│  │  └─ main.py     # app setup, startup migrations, retention sweeper
│  ├─ tests/         # pytest suite (dedicated test DB)
│  └─ Dockerfile
├─ frontend/         # Next.js app (src/app pages, src/components, src/lib)
├─ docker-compose.yml
└─ PROJECT_NOTES.md  # living reference + dated change log — read this for deep detail
```

---

## How the interview is scored

The post-interview **Interview Score** comes from a reproducible, auditable algorithm where **the model only extracts evidence** and **code does the math**:

- **Two passes:** knowledge (correctness, articulation-blind) and articulation (clarity, correctness-blind) are scored separately, so the system can flag mismatches — *"knows it but explains it badly"* (false negative) and *"fluent but hollow"* (false positive).
- **Honest about data:** a truly empty transcript returns "Not scored"; a real but short interview (even 1–2 answers) is scored and badged low-confidence rather than hidden. Non-technical chatter (greetings, logistics, small talk) is filtered out.
- **Advisory only:** output is a score + lean + flags for a human — never an auto-decision.

See **[PROJECT_NOTES.md](PROJECT_NOTES.md)** for the full architecture, data model, service breakdown, and the dated change log.

---

*Built with [Claude Code](https://claude.com/claude-code).*
