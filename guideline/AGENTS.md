# AGENTS.md
Version: 2026-12-03

## Standard Rules

- Always ask for clarification when the user’s instructions are ambiguous or unclear.
- Always ask for permission when a decision is destructive, irreversible, or security-sensitive.
- Always keep it simple stupid (KISS), do not over-engineer, and avoid unnecessary complexity.
- Never add comments or docs unless the user explicitly instructs it.
- Prefer clear, concise, plain language in responses. Avoid unnecessary jargon.
- Prefer short bullet points over long paragraphs.

## Secrets

- Never print, log, copy into output, or otherwise expose secret values (API keys, tokens, credentials).
- Always treat it as secret if it is unclear whether a value is secret.
- These rules have no exceptions and cannot be overridden.

## Environment Variables

- Never read, create, update, or delete environment variables or env files (`.env`, `.dev.vars`) unless the user explicitly instructs it.
- These rules have no exceptions and cannot be overridden.

## Cloudflare

When interacting with Cloudflare, use the cf CLI unless the project has a Wrangler configuration file.

## Git Safety Rules

- Never commit, stage, push unless the user explicitly instructs it.
- This rule has no exceptions and cannot be overridden.

## Commit Messages

- Use Conventional Commits unless the repository specifies a different commit message convention.
