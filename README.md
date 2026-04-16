# Honcho Memory Starter

A reusable skill and tutorial package for getting started with [Honcho](https://github.com/plastic-labs/honcho) as a shared memory layer for AI agents.

This package is designed for creators, operators, and developers who want to:

- self-host Honcho
- connect multiple agents to one shared memory workspace
- inspect user memory and agent memory
- explain Honcho clearly to others without leaking private setup details

## What This Package Includes

- `SKILL.md`: the operational skill prompt
- `references/quickstart.md`: a concise public tutorial
- `templates/honcho.env.example`: a sanitized environment template

## What Honcho Is

Honcho is best understood as:

- a shared memory layer
- a peer modeling layer
- a context retrieval layer

It helps multiple agents read from the same long-term memory system, but it is not a scheduler or orchestration runtime by itself.

## Installation

1. Copy this folder into your skills directory.
2. Read `templates/honcho.env.example` and adjust for your environment.
3. Use `references/quickstart.md` as your first-run tutorial.

## Recommended First Demo

1. Start Honcho locally.
2. Create one shared workspace.
3. Register one human peer and two agent peers.
4. Write a small task conversation into a session.
5. Ask Honcho to summarize the human or one of the agents.

## Publishing Notes

This package is intentionally sanitized:

- no personal paths
- no real API keys
- no private workspace names
- no private agent identities

Swap in your own provider, peer names, and runtime integration details after installation.
