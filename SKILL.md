---
name: honcho-memory-starter
description: Set up Honcho as a shared memory layer for one or more AI agents, verify it is healthy, and demonstrate how to inspect user memory, agent memory, and cross-agent context. Use when the user wants a practical Honcho tutorial, local self-hosting guide, multi-agent memory sync pattern, or a quick way to connect multiple OpenAI-compatible or custom agents to a shared memory workspace.
---

# Honcho Memory Starter

Use this skill when the user wants to:

- deploy Honcho locally
- connect multiple agents to one shared memory workspace
- understand how Honcho models `workspace`, `peer`, `session`, and `message`
- inspect what Honcho has learned about a user or an agent
- design a basic multi-agent memory topology without exposing private data

This skill is for:

- practical setup and verification
- reusable self-hosted memory patterns
- multi-agent memory synchronization
- explaining how Honcho helps coordination through shared context

This skill is not for:

- claiming Honcho is a full orchestration layer
- promising automatic agent-to-agent communication
- publishing private API keys, personal file paths, or internal identities

## Core Mental Model

Honcho is best treated as:

- a shared memory layer
- a peer and relationship modeling layer
- a context retrieval layer

Honcho is not, by itself:

- a scheduler
- a message bus
- an autonomous multi-agent orchestrator

## Recommended Topology

Use the following neutral mapping:

- `workspace`: one product, one team, or one multi-agent environment
- `peer`: each human or agent identity
- `session`: one task thread, conversation, or workflow run
- `message`: each user/agent utterance or event worth retaining

Example:

- workspace: `team-memory`
- peers: `user`, `planner-agent`, `executor-agent`, `gateway-agent`
- sessions: `support-ticket-1042`, `content-draft-2026-04-16`, `deployment-debug-01`

## Default Workflow

1. Confirm the user's goal.

- Are they deploying Honcho?
- Connecting one agent or several?
- Trying to inspect memory or teach others how to use it?

2. Explain the memory model in plain language.

- Shared workspace
- Stable peer IDs
- Task-scoped sessions
- Messages written continuously

3. Set up or verify Honcho.

Minimum checks:

```bash
curl http://127.0.0.1:8787/health
docker compose ps
```

4. Connect agents with stable peer identities.

Rules:

- never drift peer names (`planner-agent`, `Planner-Agent`, `planner_cli` should not all exist unless intentionally separate)
- keep one workspace for shared memory
- keep sessions meaningful and task-scoped

5. Demonstrate retrieval.

Good demonstrations:

- summarize the user profile
- summarize one agent profile
- inspect session context for a shared task
- compare what two agents appear to do

6. Explain collaboration boundaries.

Use this framing:

- Honcho helps agents share memory and role understanding
- orchestration still belongs to the runtime layer
- communication still belongs to the app, transport, or orchestrator

## Safe Publishing Rules

When turning a private setup into a public tutorial:

- replace real names with neutral identifiers
- remove all API keys, tokens, workspace IDs, and secrets
- remove private filesystem paths
- remove proprietary project names unless the user explicitly wants them public
- prefer generic labels like `planner-agent`, `executor-agent`, `gateway-agent`

## Output Contract

When the user asks for a tutorial or public-facing guide, return:

- a short explanation of what Honcho is
- one minimal deployment path
- one minimal multi-agent memory pattern
- one practical retrieval example
- one clear warning that Honcho is memory, not orchestration

When the user asks for implementation help, also include:

- concrete config points to set
- verification commands
- the next troubleshooting step if retrieval is empty or stale

## Suggested Public Tutorial Structure

Use this shape by default:

```md
## What It Is
## When To Use It
## Core Concepts
## Quick Start
## Connect Multiple Agents
## Inspect What Honcho Learned
## What It Does Not Do
```

## References

If you need a public-facing tutorial or reusable snippets, check:

- [README.md](./README.md)
- [references/quickstart.md](./references/quickstart.md)
- [templates/honcho.env.example](./templates/honcho.env.example)
