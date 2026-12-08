# Work with Tasks

Skill для работы с задачами: просмотр, выбор, выполнение с обязательным использованием Docs L1/L2 для актуальной документации.

## Usage

Invoke via: `/work` or "покажи задачи" or "что делать"

Optional arguments:

- `/work` — показать готовые задачи (default: 20)
- `/work -n 50` — показать больше задач
- `/work -l frontend` — только frontend задачи
- `/work pick` — автовыбор задачи по приоритету
- `/work defer honey-xxxx +3m` — отложить задачу и указать срок в комментарии
- `/work deferred` — показать отложенные задачи

---

## CRITICAL: Docs L1/L2 — MANDATORY

**Before implementing any task with external dependencies, query @neuledge/context first using the lockfile-routed package/version; use Docs L1/L2 MCP only when L1 is missing, stale, or insufficient.**

Skip only for trivial changes that don't touch library APIs (typos, comments, config values).

### How to use (2-step)

```
1. @neuledge/context MCP — query local package@version from lockfile
2. Context7 MCP — fallback only when L1 is missing, stale, or insufficient
```

When delegating to subagents — fetch docs first, include in delegation context.

---

## Step 1: Show Ready Tasks

List open Development tasks in Honey following `AGENTS.md`. Check dependencies before treating a task as ready. Show priorities and leave out historical reference documents. Use the requested display limit and component label filter when provided.

## Step 2: Task Selection Workflow

- When the user supplies a Honey ID, read it with `task_get`.
- For `/work pick`, rank eligible tasks by priority (P0 through P4). Confirm dependencies on the selected card before starting authorized work.
- Set an authorized task to `in_progress` using `task_update`.

## Step 3: Working on Task

### Rules

1. **Read task description** before starting
2. **Use Docs L1/L2** for documentation on involved libraries (MANDATORY)
3. **Gather context** — read related files, understand scope
4. **Delegate to subagent** if complex (see CLAUDE.md), include Docs L1/L2 docs in delegation
5. **Verify changes** — type-check, build, tests
6. **Submit the task for review** after verification

### Execution Pattern

```
1. task_get                      — read full description
2. Docs L1/L2: @neuledge/context first; Context7 MCP fallback only for L1 miss/stale/insufficient (MANDATORY)
3. Gather context                 — read files, search codebase
4. Implement                      — delegate or execute directly
5. Verify                         — pnpm type-check && pnpm build
6. task_update + task_comment    — submit for review and record evidence
7. Deliver the code through the authorized Git path
```

### Subagent Selection

| Domain           | Subagent                      | When                    |
| ---------------- | ----------------------------- | ----------------------- |
| DB/migrations    | `database-architect`          | Schema changes, RLS     |
| UI components    | `nextjs-ui-designer`          | New pages, components   |
| Backend services | `fullstack-nextjs-specialist` | APIs, workers           |
| Pipeline stages  | `stage-pipeline-specialist`   | Stages 1-7              |
| TypeScript types | `typescript-types-specialist` | Complex types, generics |

---

## Step 4: Submit for Review

Follow `AGENTS.md` to move verified work to `in_review` and comment with the result, verification and the PR link when available. Owner approval completes the task.

## Task Sources

Use `/process-issues` to analyze supplied reports. Propose follow-up work with `task_create` on Development in Honey and include the source report or originating task ID in the description.

## Defer Tasks (Откладывание)

Follow explicit owner direction when deferring tasks. Use `task_update` with `deferred` and record the reason or a requested revisit date with `task_comment`. To list deferred tasks, filter for `deferred` on the board. A date in the comment is a handoff for the owner. It does not schedule an automatic status change.

## Step 5: Documentation Check (Optional)

После закрытия значимых задач — проверить/обновить REF: документацию.

### Когда нужна документация

Review the relevant project documentation for changes to data models, routes, pipeline stages, stack or i18n. Find the maintained entrypoint in `.codex/project-index.md`.

### Когда НЕ нужна документация

- Bug fixes (исправления багов)
- Refactoring без изменения API
- Test fixes
- Cosmetic UI changes
- Performance optimizations (если не меняют архитектуру)

### Workflow

Open the owning documentation, edit the affected section, and record the change on the existing Honey task.

## Verification Checklist

Before closing any task:

- [ ] Task description read and understood
- [ ] Docs L1/L2 checked for involved libraries (mandatory)
- [ ] Context gathered (files, patterns, recent commits)
- [ ] Implementation complete
- [ ] `pnpm type-check` passes
- [ ] `pnpm build` passes
- [ ] Changes committed
- [ ] Task submitted for review with reason
- [ ] GitHub issue closed (if external-ref exists)
