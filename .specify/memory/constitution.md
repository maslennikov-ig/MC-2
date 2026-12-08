<!-- Tracker policy updated following the 2026-12-03 owner decision. -->

# MegaCampusAI Constitution

<!-- Defines the non-negotiable laws and principles for the MegaCampusAI project -->

## Core Principles

### I. Context-First Architecture

Before any implementation or delegation, comprehensive context gathering is **MANDATORY**. Engineers and Agents must read existing code in related files, search for similar patterns, and review relevant documentation (specs, ADRs) before writing a single line of code. Blind implementation is strictly prohibited.

### II. Single Source of Truth

Types, constants, enums, schemas, and shared logic MUST be defined in `packages/shared-types` or designated central files (e.g., `file-upload-constants.ts`). Duplication of business logic or types across packages is forbidden. Consumers must import/re-export from the shared location.

### III. Strict Type Safety (NON-NEGOTIABLE)

TypeScript `strict` mode is enforced. The use of `any` is prohibited; use `unknown` or proper types. Explicit return types are required for all functions. `pnpm type-check` must pass before any commit. Type definitions must reflect the database schema (via `database.generated.ts`) and Zod schemas.

### IV. Atomic Evolution

Break work into small, verifiable tasks. Track scope and progress in Honey Badger Tasks as described in `AGENTS.md`. Use Spec-kit when a feature needs a durable plan.

### V. Quality Gates & Security

Code must pass all quality gates before commitment: Build, Lint, Test, and Type-Check. Security best practices are enforced: Row-Level Security (RLS) for all database access, Zod validation for all inputs, and no hardcoded credentials.

### VI. Library-First Development

Before implementing custom solutions for new functionality, ALWAYS research and evaluate existing libraries or open-source tools. Use `context7` to gather comprehensive documentation and usage examples. Adapt existing solutions rather than writing from scratch whenever possible to reduce maintenance burden and leverage community standards.

### VII. Task Tracking in Honey Badger Tasks

Track MC-2 work on Development as described in `AGENTS.md`. Link follow-up proposals to the originating Honey task in their description. Submit verified work to `in_review` with evidence for the owner.

### VIII. Test-Driven Development

Tests MUST be written or updated alongside code changes. New features require tests before merge. Test coverage must not decrease. Red-Green-Refactor cycle is encouraged for complex logic. Use Vitest for unit tests, pgTAP for database tests.

### IX. Minimal Documentation

Public APIs, complex algorithms, and non-obvious decisions require inline documentation. JSDoc comments for exported functions. README.md for new packages/modules. Architecture Decision Records (ADRs) for significant architectural choices stored in `docs/adr/`.

## Tech Stack & Standards

**Runtime**: Node.js 20+ (LTS), pnpm 8+  
**Language**: TypeScript 5.3+ (Strict Mode)  
**Frameworks**: tRPC 10.x, Supabase (PostgreSQL + Auth), BullMQ, React/Next.js (Frontend)  
**Infrastructure**: Qdrant (Vector DB), Redis, Jina-v3 (Embeddings)  
**Conventions**: Monorepo (pnpm workspaces), Conventional Commits, ESLint + Prettier

## Workflow & Governance

**Agent Orchestration**: Follow the "Orchestrator" pattern defined in `CLAUDE.md`.
**Task Management**: Honey Badger Tasks is the MC-2 tracker. See `AGENTS.md`.
**Planning**: Use `/speckit.specify` → `/speckit.plan` → `/speckit.tasks` for features >1 day.
**Testing**: Tests (Vitest/pgTAP) are mandatory for new features. TDD encouraged.
**Review**: All changes are subject to automated CI checks and code review standards.

## Governance

This Constitution supersedes all other development practices. Amendments require explicit documentation, justification, and a version bump. Runtime guidance is provided in `CLAUDE.md` (Agent Rules) and `README.md` (Project Overview), but they must align with these core principles.

**Version**: 1.3.0 | **Ratified**: 2025-11-25 | **Last Amended**: 2026-12-08
