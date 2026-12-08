# MegaCampus Course Generator - Project Context

> **IMPORTANT**: This file overrides default behavior. Follow strictly.

## Project Workflow

Follow [AGENTS.md](../AGENTS.md) for orchestration, delivery and the Honey task workflow.

### Core Rules

**1. GATHER CONTEXT FIRST** — Read code, search patterns, check commits. NEVER implement blindly.

**2. VERIFY** — Never trust agent output without verification:

- Run `pnpm type-check && pnpm build`
- Check for regressions

**3. NEVER DISCARD CHANGES**

- **FORBIDDEN**: `git reset`, `git checkout --`, `git stash`
- **ALWAYS** commit all uncommitted changes or ASK user first

---

## Tech Stack

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript 5.x strict mode
- **Backend**: tRPC + BullMQ workers
- **Database**: Supabase (PostgreSQL + Realtime)
- **Monorepo**: pnpm workspaces
- **Packages**: `packages/web`, `packages/course-gen-platform`, `packages/shared-types`

## Code Standards

- **Type-check + build** must pass before commit
- Use `pnpm type-check` and `pnpm build`
- No hardcoded credentials
- Use Zod for schema validation
- Prefer async/await over callbacks

## Project Structure

```
packages/
├── web/                    # Next.js frontend
├── course-gen-platform/    # Backend: tRPC, BullMQ workers, LLM services
└── shared-types/           # Shared TypeScript types and Zod schemas
```

## Single Source of Truth

NEVER duplicate types — always import from `@megacampus/shared-types`:

| Type             | File                                   |
| ---------------- | -------------------------------------- |
| Database types   | `shared-types/src/database.types.ts`   |
| Analysis schemas | `shared-types/src/analysis-schemas.ts` |
| Common enums     | `shared-types/src/common-enums.ts`     |

## Branches & Deployment

| Branch    | Environment | URL                          |
| --------- | ----------- | ---------------------------- |
| `develop` | Dev         | https://dev.ai.megacampus.ru |
| `master`  | Staging     | https://ai.megacampus.ru     |

- Work on `develop`
- `git push` → auto-deploy to Dev
- Merge to `master` → auto-deploy to Staging

## Common Commands

```bash
pnpm type-check               # TypeScript check
pnpm build                    # Build all packages
pnpm test                     # Run tests
pnpm dev                      # Dev server
```
