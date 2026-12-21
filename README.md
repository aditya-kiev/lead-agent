> Superseded by github.com/aditya-kiev/leadpulse

# Lead Qualification Agent

An AI-powered lead qualification system built with LangGraph, FastAPI, and Google Gemini. It engages website leads via a webhook API, collects qualification data, scores leads against an ICP (real estate / insurance), handles objections, books meetings, and optionally sends SMS notifications.

## Quick Start

```bash
# Dependencies
pip install -r requirements.txt

# Environment (see .env.example or env vars below)
export GEMINI_API_KEY="..."
export DATABASE_URL="postgresql+asyncpg://..."

# Run
uvicorn app.main:app --reload
```

## Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | `""` | Google Gemini API key |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Model name |
| `DATABASE_URL` | `postgresql+asyncpg://postgres:postgres@localhost:5432/lead_agent` | Postgres connection |
| `REDIS_URL` | `None` | Optional Redis connection |
| `API_KEY` | `""` | Shared secret for endpoint auth (empty = skip) |
| `ALLOWED_ORIGINS` | `[]` | CORS origins (JSON array) |
| `TWILIO_ACCOUNT_SID` | `""` | Twilio SMS (empty = stub) |
| `TWILIO_AUTH_TOKEN` | `""` | Twilio auth token |
| `TWILIO_FROM_NUMBER` | `""` | Twilio sender number |
| `CALENDLY_API_KEY` | `""` | Calendly API key (empty = stub) |
| `CALENDLY_EVENT_TYPE_URI` | `""` | Calendly event type URI |
| `CALENDLY_USER_URI` | `""` | Calendly user URI |
| `QUALIFICATION_THRESHOLD_HOT` | `0.7` | Score threshold for hot lead |
| `QUALIFICATION_THRESHOLD_WARM` | `0.4` | Score threshold for warm lead |
| `HUMAN_HANDOFF_CONFIDENCE` | `0.3` | Confidence below this → human handoff |
| `VERTICAL` | `generic` | Business persona: `generic`, `real_estate`, or `insurance` |
| `BUSINESS_NAME` | `Your Business Name` | Name used in all lead-facing prompts |
| `DEBUG` | `false` | Enable debug router |

## Graph Structure (LangGraph)

```
greeting ──→ info_collection ──→ qualification ──→ handle_next ──→ ...
  │               │                   │                │
  ├→ faq          └→ (loop)           └→ (always        ├→ objection_handling
  └→ info_collection                   handle_next)      ├→ meeting_booking
                                                          ├→ human_handoff
                                                          ├→ faq
                                                          ├→ info_collection
                                                          └→ end
```

- **greeting**: Detect intent (purchase / support / information)
- **info_collection**: Collect missing fields one at a time
- **qualification**: Score lead (budget, timeline, industry, problem, intent) + ICP bonus
- **handle_next**: LLM-based objection detection on last user message
- **objection_handling**: Address pricing / timing / trust / competition / need / authority objections
- **meeting_booking**: Suggest Calendly slots or stub slots, confirm booking
- **human_handoff**: Escalate low-confidence or explicit human requests
- **end**: Summarize and close

### Two-State Persistence

1. **Postgres (authoritative)**: `memory_service.load_state()` / `.save_state()` persists lead fields, `conversation_stage`, and `current_node` across restarts and workers. Merged at the start of every `run_agent()` call.
2. **LangGraph MemorySaver**: Within-`ainvoke` consistency only. Not relied upon across HTTP requests.

## Project Map

| File | Role |
|---|---|
| `app/main.py` | FastAPI app, CORS, router mounting |
| `app/api/webhook.py` | `/webhook/start` and `/webhook/message` endpoints |
| `app/api/conversation.py` | `/conversation/` CRUD endpoints |
| `app/api/debug.py` | `/debug/state` (only when `DEBUG=true`) |
| `app/api/deps.py` | `verify_api_key` dependency |
| `app/agent/graph.py` | LangGraph workflow definition and `run_agent()` |
| `app/agent/state.py` | `AgentState` TypedDict and `get_initial_state()` |
| `app/agent/nodes/` | 8 graph node factories (greeting, info_collection, qualification, faq, objection_handling, meeting_booking, human_handoff, end_conversation) |
| `app/agent/tools/` | CRM stub, calendar (Calendly/stub), lead scoring (ICP), SMS (Twilio/stub), objection detection (LLM) |
| `app/agent/prompts/templates.py` | System prompts for every node |
| `app/config/settings.py` | Pydantic Settings with env var loading |
| `app/database/models.py` | SQLAlchemy `LeadConversation` model |
| `app/services/memory.py` | `MemoryService` for Postgres state persistence |
| `app/tests/` | 40 pytest tests across API, graph, persistence, qualification, SMS, calendar, objection detection |

## API

### `POST /webhook/start`
Start a new conversation.

### `POST /webhook/message`
Continue an existing conversation. Requires `X-API-Key` header when `API_KEY` is set.

### `GET /debug/state/{session_id}`
Inspect raw agent state (only when `DEBUG=true`).

## Email Alerts (Resend)

When a lead's `qualification_score` crosses `QUALIFICATION_THRESHOLD_HOT`, the
first time that happens for a given session an email alert is sent via [Resend](https://resend.com).
The alert includes lead name, budget, timeline, score, and meeting time.

- Configure `RESEND_API_KEY`, `NOTIFY_EMAIL`, `RESEND_FROM_EMAIL` in env (see `.env.example`)
- Without domain verification you can only send **from** `onboarding@resend.dev` **to** your own email
- Deduplication: `hot_alert_sent_at` column prevents duplicate alerts per session

## Dashboard

A minimal client-facing dashboard is available at `/dashboard`:

- Lists all leads (name, budget, status, score, stage, meeting time)
- Sorted by score descending (hottest first)
- Each row expands to show the full conversation transcript
- Requires HTTP Basic Auth (`DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD`)
- CSV export at `/leads/export.csv`

## Database Backups

Automated daily via GitHub Actions. Configure `DATABASE_URL` as a repository secret.

- Backup script: `scripts/backup_db.sh`
- Workflow: `.github/workflows/backup-db.yml`
- Artifacts retained for 90 days
- See `docs/postgres-migration.md` for the Neon migration runbook

## CRM Webhook

When `CRM_WEBHOOK_URL` is set, lead data is POSTed as JSON on every create/update
(via the `end_conversation` node). Retry: up to 3 attempts (1s/3s/9s backoff) on
5xx/network errors, then give up. Configure `CRM_WEBHOOK_SECRET` for optional
sender validation via the `X-Webhook-Secret` header.

## Tests

```bash
pytest -v
# ~80 passed
```
