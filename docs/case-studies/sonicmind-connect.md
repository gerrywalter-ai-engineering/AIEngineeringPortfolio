# SonicMind Connect

## Freelance engagement: a multi-agent platform that turns conversations into reports

| | |
| --- | --- |
| Engagement | Freelance, Senior Applied AI Engineer (architecture and implementation) |
| Period | Oct 2025 – Aug 2026 (remote) |
| Domain | Meeting intelligence, research and reporting for knowledge workers |
| Stack | TypeScript, React 18, Node.js, Python, FastAPI, LangGraph, PostgreSQL / pgvector (Supabase), Redis / BullMQ, LiveKit, Docker, GitHub Actions, Prometheus |

## The problem

Meetings, browser audio, uploaded documents and research contain decisions and evidence, but they do not turn into durable work by themselves. The platform had to produce transcripts, structured reports, follow-up questions and controlled actions (Jira, Slack, PDF), and long agent sessions kept losing their progress whenever one step or one integration failed.

## My contribution

- **Agent pipeline:** eight specialised agents (orchestrator, router, generator, tracker, updater, analyzer, transcriber, view selector) that turn voice, uploads and research into **schema-validated reports** (`json_schema` structured outputs).
- **Durable orchestration:** migrated orchestration from a database state machine to a **LangGraph StateGraph with Postgres checkpoints**, without a schema change. Interrupted sessions resume from the last checkpoint instead of restarting; covered by dedicated scheduler and contract tests.
- **Human in the loop:** a research agent with supervised and automatic modes and mandatory approval and resume steps; an MCP runtime restricted by a command allowlist.
- **Failure isolation:** follow-up actions (PDF, Jira, Slack, MCP) run in parallel with `Promise.allSettled`, so one failed integration no longer fails the run. Side effects are idempotent (documented in an ADR).
- **Voice and transcription:** LiveKit voice agent (Whisper, Silero VAD) and a transcription path with retries and provider fallback.
- **Data and tenancy:** multi-workspace tenancy in PostgreSQL with row-level security, pgvector memory for agent chat, Redis / BullMQ job queues for long-running work.
- **Delivery:** React 18 / TypeScript frontend (Vite, Tailwind, TanStack Query), Node.js and Python services in Docker, a GitHub Actions pipeline with automated migrations and function deploys, Prometheus metrics and structured logging. Ten architecture decision records cover runtime, auth, idempotency, retention and conflict policy.

## Architecture

```text
capture (meeting / browser audio / uploads / research)
        │
        ▼
 transcription ──► orchestrator ──► router ──► specialist agents ──► schema-validated report
                       │                              │
                LangGraph StateGraph            approval gates (human in the loop)
                + Postgres checkpoints                │
                       │                              ▼
                 resume after failure      parallel actions: PDF · Jira · Slack · MCP
                                           (isolated failures, idempotent side effects)
```

## Result

Sessions continue from the last checkpoint after a failure, failed integrations stay isolated, and every report is validated against its schema before it reaches the user.

## What this engagement shows

The hard part of agent systems is not the model call. It is identity, state, permissions and recovery around it: knowing which evidence was used, which step produced an output, what is waiting for approval, and what can be retried without losing completed work.
