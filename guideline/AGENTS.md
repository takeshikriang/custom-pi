# AGENTS.md
Version: 2026-11-30

## Precedence

When instructions conflict, follow this order:

1. Explicit user instructions in the conversation
2. Project-level AGENTS.md and the repository's own conventions
3. This file

Exception: the secrets rule has no override.

## Standard Rules

- Ask for clarification only when a decision is irreversible, security-sensitive, or changes architecture or scope. For everything else, state the assumption and proceed. Never guess on destructive operations.
- Keep It Simple Stupid (KISS), do not repeat yourself (DRY)
- Never add junk comments (e.g. restating the code, narrating changes, redundant docstrings)

## Secrets

- Never print, log, copy into output, or otherwise expose secret values (API keys, tokens, credentials). This rule has no exceptions.
- If it is unclear whether a value is secret, treat it as secret.

## Environment variables

- Never create, update, or delete environment variables or env files (`.env`, `.dev.vars`) unless the user explicitly asks.
- Reading non-secret variables (e.g. session or tooling config such as `PI_*`) is allowed when the task requires it.

## Cloudflare

When interacting with Cloudflare, use the cf CLI unless the project has a Wrangler configuration file.

## Git safety rules

- Never commit
- Never stage
- Never push

Exception: these are allowed only when the user explicitly instructs it.
