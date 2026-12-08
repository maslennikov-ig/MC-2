# Repository Guidelines

`AGENTS.md` is the primary portable contract for this repository. Read it first, then read `.codex/orchestrator.toml`, then `.codex/handoff.md`.

## Repository Shape

- Single-repo pnpm monorepo with:
  - `packages/web` — frontend
  - `packages/course-gen-platform` — backend/platform
  - `packages/shared-types` — shared contracts
- Delivery defaults:
  - `develop` is the dev delivery branch
  - `master` is the staging branch
  - `/push-dev` is the normal dev delivery path
  - `/push` is the release/version flow
  - `/deploy` is the staging deploy flow
  - `/push` runs **before** `/deploy`: every production release carries a tag. Skipping it is how the
    release loop died between 2026-04-10 (`v0.31.40`) and 2026-09-02 — five months of production
    deploys with no tag, no `CHANGELOG.md` entry, and no way to name what is running.

## Task Tracker

Use [Honey Badger Tasks](https://tasks.hoba.ceo) through the `honey-tasks` MCP as the single source for the MC-2 queue, statuses, and dependencies.

- Start with `boards_list`, select the Development board (`development`), and call `tasks_list` with `boardId: "development"` and the relevant statuses. Paginate with `nextOffset` and identify MC-2 work by `component:mc2` or explicit project affiliation, including titles that start with `[MC-2]`. Use `task_get` directly when a `honey-*` ID is already known.
- Use `task_create` on `development` with a title starting with `[MC-2]` for proposals in `triage`. Use `task_update` with `in_progress` when starting authorized work. After scoped verification, submit for review with `in_review` and add a short `task_comment` covering the result and verification. The owner manages completion (Done), boards, and access.
- Use GitHub for code, branches, PRs, and reviews. Reference the `honey-*` ID in the PR.
- Legacy `.beads/` data and historical `mc2-*` IDs are preserved for reference. Keep Beads initialization and agent setup (`bd init` and `bd setup`) disabled for MC-2. Linear is retired and MC-2 uses Honey without a secondary task queue or synchronizer. If the MCP is unavailable, report the access gap and return to the Development board when access is available.

## Canonical Verification

Use the repo-local verification commands from `.codex/orchestrator.toml`.
Use `scripts/orchestration/run_process_verification.sh` as the process-verification entrypoint before claiming the orchestration layer is in a good state.
Use `scripts/orchestration/run_stage_closeout.py --stage <stage_id>` when a stage is actually closing; it is the canonical two-phase closeout entrypoint.

Use `scripts/orchestration/check_stranded_commits.py` before claiming that finished work is delivered. It reports commits that exist only on a side branch and never reached `develop`, matching by commit subject because cherry-pick and squash change sha, tree and patch-id. On 2026-07-27 an audit found three finished, reviewed, closed changes stranded for weeks. `/push-dev` runs it as an advisory step after delivery. Knowingly undelivered branches belong in `.codex/stranded-commit-allowlist.txt` with a recorded reason.

A **delivered** branch is deleted by `/push-dev` itself, locally and on `origin`, once `git merge-base --is-ancestor` confirms `develop` contains it. Left alone, delivery debris accumulates: on 2026-08-22 there were 200 remote and 69 local branches, of which 190 held nothing that was not already in `develop`. Their shas are in `.codex/deleted-branches-2026-08-22.tsv`, because deleting a branch removes a name, not commits.

Typical code-change gates in this repo include:

- `pnpm type-check`
- `pnpm build`

## Autonomy Policy

- Act without asking on reversible local work: reading files, editing tracked repo files, updating repo-local orchestration docs, running local verification, and updating the authorized Honey task.
- Ask before destructive, hard-to-reverse, or high-impact externally visible actions that are not already explicitly required by the repo contract.
- Always ask before deploys, prod/staging mutations, permission scope expansion, force-push/history rewrite, or when requirements remain materially ambiguous.

## Safety Boundaries

- Import shared contracts only from `@megacampus/shared-types`.
- Never hardcode credentials or store unsafe env values in tracked files.
- Prefer isolated worktrees or feature branches for delegated or parallel streams; do not treat the dirty primary worktree as a safe delegation baseline.
- Do not leave silent technical debt. Fix in-scope issues before close; any justified defer must be explicit, bounded, tracked in Honey, and listed in `.codex/handoff.md` under `Explicit defers`.

## Operational State

- `.codex/orchestrator.toml` is the machine-readable repo-local contract.
- `.codex/handoff.md` is current-state only.
- `.codex/stages/<stage_id>/summary.md` stores tracked stage summaries.
- `.codex/stages/<stage_id>/artifacts/<task_id>.md` stores tracked delegated artifacts.
- `.codex/subagent-spawn-template.md` is the prompt skeleton for Codex subagents; `.codex/manual-agent-prompt-template.md` is fallback only.
- `.codex/agent-reports/` is the legacy local-only pre-v2 archive.
- `scripts/orchestration/validate_artifact.py` validates tracked artifacts.
- `scripts/orchestration/check_stage_ready.py <stage_id>` is the minimal hard stop before stage close.
- `scripts/orchestration/run_stage_closeout.py --stage <stage_id>` runs stage-close verification before delivery.
- `scripts/orchestration/cleanup_stage_workspace.py --stage <stage_id>` removes safe local worktrees and branches for completed stage deliveries.
- `scripts/orchestration/check_stranded_commits.py` detects undelivered work; `.codex/stranded-commit-allowlist.txt` records the branches that are knowingly not in `develop` and why.

## Knowledge Graph

- This repo uses a local Graphify graph under `graphify-out/`. Query it before broad search for architecture, impact, decisions, or unfamiliar code; it indexes documentation as well as code.
- A missing local graph is not permission to hand-search. Use an existing suitable sibling or owner graph explicitly with `--graph <path>`, say whose graph you used, and treat it as read-only orientation. Because it may describe another branch or worktree, confirm the exact file in the current tree.
- Use focused `graphify query`, `graphify path`, or `graphify explain`; do not paste `graphify-out/graph.json` into chat context.
- The project-local Codex `PreToolUse` hook that runs `graphify hook-check` is allowed for Bash reminders.
- Do not install Graphify git hooks or configure external semantic/model backends unless explicitly asked.
- During closeout, record `graph-reviewed: used`, `graph-reviewed: updated`, `graph-reviewed: no-change-needed`, or `graph-reviewed: blocked`.
- Graphify refresh policy: read-only audits only read/query; after code/docs/architecture/durable workflow changes, refresh the local graph during closeout when ownership/worktree state is safe, otherwise record `graph-reviewed: blocked` or `graph-reviewed: no-change-needed` with a concrete reason. Do not use external semantic/model/API modes or Graphify git hooks without explicit approval.
