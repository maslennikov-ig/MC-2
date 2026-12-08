# Project Guidelines

## Workflow

Follow `AGENTS.md` for orchestration and the Honey Badger Tasks workflow. The verification and delivery contract lives in `.codex/orchestrator.toml`, and the current handoff is in `.codex/handoff.md`.

## Stack

Next.js 15, TypeScript 5.x strict, tRPC, BullMQ, Supabase, pnpm workspaces.

Packages: `web`, `course-gen-platform`, `shared-types`.

## Rules

- `pnpm type-check && pnpm build` before commit
- Import types from `@megacampus/shared-types` only
- Never hardcode credentials
- Work on `develop`, push = auto-deploy to dev.ai.megacampus.ru

## Session End

Follow the authorization and Git safety rules in `AGENTS.md`.
