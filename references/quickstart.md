# Honcho Quick Start

## What Honcho Does Well

Use Honcho when you want:

- one memory backend for multiple agents
- stable user profiles across sessions
- agent-specific memory and role separation
- a way to retrieve context before acting

Do not treat Honcho as:

- a task router
- a multi-agent scheduler
- an automatic transport layer between agents

## Core Concepts

- `workspace`: the shared memory universe
- `peer`: a person or agent
- `session`: a task thread or conversation
- `message`: one piece of interaction written into memory

## Minimal Deployment

Start Honcho with Docker Compose and verify health:

```bash
curl http://127.0.0.1:8787/health
docker compose ps
```

Healthy output should include an `ok` health response and running `api`, `deriver`, `database`, and `redis` services.

## Minimal Multi-Agent Pattern

Use one shared workspace and stable peer IDs:

- workspace: `team-memory`
- peers:
  - `user`
  - `planner-agent`
  - `executor-agent`
  - `gateway-agent`

Use task-scoped sessions such as:

- `deployment-debug-01`
- `content-draft-2026-04-16`
- `support-ticket-1042`

## Why This Works

With that layout:

- all agents can share the same long-term memory universe
- each agent still has an independent identity
- Honcho can form separate user and agent representations
- session history remains scoped to actual tasks

## How To Inspect Memory

Typical checks:

- summarize the user
- summarize one agent
- inspect context for one session
- compare two agents by reading their respective context

In practice, this lets your planner read what your executor already learned, or lets your gateway agent keep the same user preferences across tools.

## Collaboration Reality Check

Honcho supports multi-agent collaboration by improving shared memory and role understanding.

It does not automatically:

- send messages between agents
- decide who should act next
- resolve task ownership
- replace your orchestrator

That layer still belongs to your runtime, app, or agent framework.
