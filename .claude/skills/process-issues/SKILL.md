---
name: process-issues
description: Process MC-2 issues in Honey, review supplied reports and comments, find similar cases, and propose a fix plan
version: 1.1.0
---

# Process MC-2 Issues

Automated workflow for processing GitHub Issues from repository.

## CRITICAL REQUIREMENTS

> **YOU MUST FOLLOW THESE RULES. NO EXCEPTIONS.**

### 1. Use the MC-2 Honey Task

Read the selected task via `task_get` or follow the queue workflow in `AGENTS.md`. Propose untracked issues in triage. Use the existing Honey ID for authorized fixes. A supplied GitHub issue is historical evidence.

### 2. READ ISSUE COMMENTS (MANDATORY)

**ALWAYS read comments to issues — they contain valuable insights:**

```bash
# View issue with all comments
gh issue view <number> --comments

# Or via API for structured data
gh api repos/{owner}/{repo}/issues/<number>/comments --jq '.[].body'
```

**What to analyze in comments:**

- **User clarifications**: Additional context about the problem
- **Suggested solutions**: Community/team members often propose fixes
- **Workarounds**: Temporary solutions that hint at root cause
- **Related issues**: Links to other issues with same problem
- **Screenshots/logs**: Additional debugging information

**Decision making for suggestions:**

| Suggestion Type       | Action                                          |
| --------------------- | ----------------------------------------------- |
| Clear fix with code   | Verify correctness, adopt if valid              |
| Architecture proposal | Evaluate complexity, discuss with user if major |
| Workaround            | Note it, but look for proper fix                |
| Conflicting advice    | Analyze trade-offs, choose best approach        |
| Outdated advice       | Check if still relevant to current codebase     |

**Include in analysis:**

```markdown
### Comments Analysis

- **Useful suggestions**: <list helpful comments>
- **Decision**: Adopt / Modify / Reject with reason
```

### 3. SEARCH SIMILAR PROBLEMS FIRST (MANDATORY)

**Before fixing ANY issue, search BOTH sources:**

#### 2a. Search in Honey

Use `tasks_list` on Development with issue keywords and `status: "closed"` to find resolved cases. Use `task_get` to inspect root cause, approach and affected files.

#### 2b. Search in GitHub (closed issues)

```bash
# Search closed issues
gh issue list --state closed --search "<keyword>"

# View specific closed issue for context
gh issue view <number>
```

#### 2c. If found similar resolved issue

1. **From Honey**: Read task description for root cause and fix approach
2. **From GitHub**: Read the closing comment — contains solution
3. Apply same solution pattern if applicable
4. **Reference in your fix**: `Similar to honey-xxx / gh-NN. Same fix applied.`

### Docs L1/L2 is mandatory

**ALWAYS query documentation before implementing:**

```
@neuledge/context MCP first with package@version from lockfile; Context7 MCP fallback: resolve-library-id -> query-docs
```

**When to use:**

- React/Next.js patterns
- Supabase queries
- BullMQ job handling
- Any external library involved

### 5. TASK COMPLEXITY ROUTING

**Route tasks by complexity:**

| Complexity  | Examples                              | Action                   |
| ----------- | ------------------------------------- | ------------------------ |
| **Simple**  | Typo fix, single import, config value | Execute directly         |
| **Medium**  | Multi-file fix, migration, API change | **Delegate to subagent** |
| **Complex** | Architecture change, new feature      | Ask user first           |

**Subagent selection for MEDIUM tasks:**

| Domain           | Subagent                      | When                    |
| ---------------- | ----------------------------- | ----------------------- |
| DB/migrations    | `database-architect`          | Schema changes, RLS     |
| UI components    | `nextjs-ui-designer`          | New pages, components   |
| Backend services | `fullstack-nextjs-specialist` | APIs, workers           |
| Types            | `typescript-types-specialist` | Complex types, generics |
| Pipeline stages  | `stage-pipeline-specialist`   | Stages 1-7              |

### 6. ISSUE LABELS → PRIORITY MAPPING

| GitHub Label  | Priority | Description                   |
| ------------- | -------- | ----------------------------- |
| `bug`         | P1-P2    | Bug fix (severity determines) |
| `enhancement` | P2-P3    | Feature improvement           |
| `UX`          | P2       | User experience issue         |
| `A11Y`        | P3       | Accessibility                 |
| `feature`     | P3       | New feature request           |

### 7. BUG FIXING PRINCIPLES

> **This is PRODUCTION. Every bug matters.**

**Fix fundamentally, not superficially:**

- Find and fix the ROOT CAUSE, not just symptoms
- If error happens in function X but cause is in function Y → fix Y
- Don't add workarounds/hacks that mask the problem
- Ask: "Why did this happen?" until you reach the actual cause

**Quality over speed:**

- Take time to understand the full context
- Test the fix mentally: "What else could break?"
- Check for similar patterns elsewhere in codebase
- One good fix > multiple quick patches

---

## Usage

Invoke via: `/process-issues` or "обработай GitHub issues"

Optional arguments:

- `/process-issues --label=bug` — only bug issues
- `/process-issues --limit=5` — process max 5 issues
- `/process-issues 123` — process specific issue #123

---

## Workflow

### Step 1: Fetch MC-2 Tasks

Use the Honey queue workflow in `AGENTS.md`. Read the selected task and comments. If the task references a GitHub issue, read that supplied report for context.

### Step 2: Analyze Each Issue

For each open issue:

1. **Read issue details**:

   ```bash
   gh issue view <number>
   ```

2. **Read and analyze comments** (MANDATORY):

   ```bash
   # View issue with all comments
   gh issue view <number> --comments

   # Or get comments via API for parsing
   gh api repos/{owner}/{repo}/issues/<number>/comments
   ```

   **Analyze each comment for:**
   - Proposed solutions or code fixes
   - Additional context/reproduction steps
   - Links to related issues or PRs
   - Workarounds that hint at root cause

   **Make decision**: Adopt useful suggestions, note rejected ones with reason.

3. **Extract key information**:
   - Issue type (bug/feature/enhancement)
   - Affected files/components (from description)
   - Error messages (if bug)
   - Expected behavior
   - **Useful suggestions from comments**

4. **Search for similar resolved issues** (MANDATORY):

   ```bash
   # In Honey: tasks_list on Development with keywords from the report.

   # In GitHub
   gh issue list --state closed --search "<keyword>"
   ```

### Step 3: Create Analysis Plan

For each issue, generate:

```markdown
## Issue #NN: <title>

### Type & Priority

- Type: bug | feature | enhancement | UX
- Priority: P0 (blocker) | P1 (critical) | P2 (important) | P3 (nice-to-have)

### Comments Analysis

- **Total comments**: N
- **Useful suggestions**:
  - @user1: "Suggested fix X" → **Adopt** (valid approach)
  - @user2: "Try workaround Y" → **Note** (temporary, need proper fix)
  - @user3: "Related to #MM" → **Investigate** (check linked issue)
- **Rejected suggestions**:
  - @user4: "Do Z" → **Reject** (outdated, doesn't match current architecture)

### Similar Issues Found

- Honey: honey-xxx (similar problem with X, fixed by Y)
- GitHub: #NN (same root cause, fix in commit abc123)

### Root Cause Analysis

<Why this happens>

### Proposed Solution

1. <Step 1>
2. <Step 2>

### Files to Modify

- `path/to/file1.ts` — description
- `path/to/file2.tsx` — description

### Subagent Assignment

- Subagent: <name> | Execute directly
- Complexity: Simple | Medium | Complex

### Docs L1/L2 Queries Needed

- [ ] Next.js: <topic>
- [ ] Supabase: <topic>
```

### Step 4: Propose Follow-up Tasks

Check for duplicates in Honey. For new work, use `task_create` on Development with a `[MC-2]` title, priority, root cause, and source reference. The proposal enters `triage`.

**Task description template:**

```
GitHub Issue: #<number>
Root Cause: <why this happens>
Solution: <what needs to be done>
Files: <list of files>
Similar to: honey-xxx / gh-NN (if found)
```

### Step 5: Propose Execution Plan

Present to user:

```markdown
## GitHub Issues Processing Plan

### Summary

| #   | Issue | Type | Priority | Similar Found | Subagent           |
| --- | ----- | ---- | -------- | ------------- | ------------------ |
| 1   | #NN   | bug  | P1       | honey-xxx       | database-architect |
| 2   | #MM   | UX   | P2       | —             | nextjs-ui-designer |

### Honey Tasks Created

- honey-aaa: Issue #NN (P1)
- honey-bbb: Issue #MM (P2)

### Execution Order (by priority)

1. **P0-P1 (Critical)**: #NN, #MM
2. **P2 (Important)**: #XX
3. **P3 (Nice-to-have)**: #YY

### Questions for User

- Issue #ZZ: Need clarification on <topic>
- Issue #WW: Complex change, approve approach?

### Ready to Execute?

- [ ] Approve plan
- [ ] Modify priorities
- [ ] Skip certain issues
```

### Step 6: Execute Fixes (After User Approval)

**For each issue in priority order:**

1. **Claim the authorized Honey task** with `task_update` and `in_progress`.

2. **Use Docs L1/L2** (if needed):

   ```
   @neuledge/context MCP first with package@version from lockfile; Context7 MCP fallback: resolve-library-id -> query-docs
   ```

3. **Delegate or Execute**:
   - Simple: Execute directly
   - Medium: Delegate to subagent
   - Complex: Ask user first

4. **Verify**:

   ```bash
   pnpm type-check
   pnpm build
   ```

5. **Submit the Honey task for review** with `task_update` and `in_review`. Comment with the fix, verification evidence and available PR link.

### Step 7: Summary Report

```markdown
## Issues Processing Complete

### Results

| Issue | Status   | Honey Task | Commit |
| ----- | -------- | ---------- | ------ |
| #NN   | Fixed    | honey-aaa    | abc123 |
| #MM   | Fixed    | honey-bbb    | def456 |
| #XX   | Deferred | honey-ccc    | —      |

### Deferred Issues (need user input)

- #XX: <reason>

### Commits Made

- `abc123`: fix: <description>
- `def456`: feat: <description>

### Validation

- Type Check: PASS
- Build: PASS
```

---

## Issue Categories & Subagents

| Pattern in Issue        | Category      | Subagent                      | Priority |
| ----------------------- | ------------- | ----------------------------- | -------- |
| `silent failure`        | Bug           | Same domain subagent          | P1       |
| `not displayed`         | UI Bug        | `nextjs-ui-designer`          | P2       |
| `not editable`          | UI Bug        | `nextjs-ui-designer`          | P2       |
| `focus`, `scroll`       | UX            | `nextjs-ui-designer`          | P2       |
| `keyboard`, `a11y`      | Accessibility | `nextjs-ui-designer`          | P3       |
| `Stage N`               | Pipeline      | `stage-pipeline-specialist`   | P2       |
| `database`, `migration` | DB            | `database-architect`          | P2       |
| `tRPC`, `API`           | Backend       | `fullstack-nextjs-specialist` | P2       |
| `type error`            | Types         | `typescript-types-specialist` | P2       |

---

## Verification Checklist

Before marking ANY issue as fixed:

- [ ] Issue comments read and analyzed
- [ ] Useful suggestions considered (adopted/rejected with reason)
- [ ] Similar issues searched (Honey + GitHub)
- [ ] Honey task exists for this issue
- [ ] Docs L1/L2 checked for relevant docs
- [ ] Root cause identified (not just symptom)
- [ ] Modified files reviewed with Read tool
- [ ] `pnpm type-check` passes
- [ ] `pnpm build` passes (or known pre-existing failures)
- [ ] GitHub issue closed with comment
- [ ] Verified Honey task submitted for review with evidence

---

## Quick Reference

- `tasks_list` to find MC-2 tasks as described in `AGENTS.md`.
- `task_get` for the selected task, comments and dependencies.
- `task_create` for a triage proposal.
- `task_update` and `task_comment` to submit verified work for review.
- `gh issue view <number> --comments` for a historical issue cited as evidence.

## Reference Docs

- CLAUDE.md: Main orchestration rules
- Task tracker: `AGENTS.md`
- Process Logs: `.claude/skills/process-logs/SKILL.md` (similar workflow)
