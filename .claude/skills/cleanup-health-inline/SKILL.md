---
name: cleanup-health-inline
description: Inline orchestration workflow for dead code detection and removal with Honey task tracking. Provides step-by-step phases for dead-code-hunter detection, priority-based cleanup with dead-code-remover, and verification cycles.
version: 3.0.0
---

# Cleanup Health Check (Inline Orchestration)

You ARE the orchestrator. Execute this workflow directly without spawning a separate orchestrator agent.

## Workflow Overview

```
Task scope → Detection → Create Issues → Remove by Priority → Record Fixes → Verify → Submit for review
```

**Max iterations**: 3
**Priorities**: critical → high → medium → low
**Honey task tracking**: Automatic issue tracking

---

## Phase 1: Pre-flight & Task scope

1. **Setup directories**:

   ```bash
   mkdir -p .tmp/current/{plans,changes,backups}
   ```

2. **Validate environment**:
   - Check `package.json` exists
   - Check `type-check` and `build` scripts exist

3. Read the authorized Honey task and its scope. Follow `AGENTS.md` for task tracking.

4. **Initialize TodoWrite**:
   ```json
   [
     {
       "content": "Dead code detection",
       "status": "in_progress",
       "activeForm": "Detecting dead code"
     },
     { "content": "Create Honey proposals", "status": "pending", "activeForm": "Creating issues" },
     {
       "content": "Remove critical dead code",
       "status": "pending",
       "activeForm": "Removing critical dead code"
     },
     {
       "content": "Remove high priority dead code",
       "status": "pending",
       "activeForm": "Removing high dead code"
     },
     {
       "content": "Remove medium priority dead code",
       "status": "pending",
       "activeForm": "Removing medium dead code"
     },
     {
       "content": "Remove low priority dead code",
       "status": "pending",
       "activeForm": "Removing low dead code"
     },
     { "content": "Verification scan", "status": "pending", "activeForm": "Verifying cleanup" },
   ]
   ```

---

## Phase 2: Detection

**Invoke dead-code-hunter** via Task tool:

```
subagent_type: "dead-code-hunter"
description: "Detect all dead code"
prompt: |
  Scan the entire codebase for dead code:
  - Unused imports and exports
  - Commented out code blocks
  - Unreachable code
  - Debug statements (console.log, debugger)
  - Unused variables and functions
  - Unused dependencies
  - Categorize by priority (critical/high/medium/low)

  Generate: dead-code-report.md

  Return summary with dead code counts per priority.
```

**After dead-code-hunter returns**:

1. Read `dead-code-report.md`
2. Parse dead code counts by priority
3. If zero dead code → skip to Phase 7 (Final Summary)
4. Update TodoWrite: mark detection complete

---

## Phase 3: Track Findings in Honey

Check for duplicates on the Development board following `AGENTS.md`. Use `task_create` to propose new work in triage, with the `[MC-2]` prefix, priority, affected paths, evidence, and a reference to the parent task where applicable. Fix only findings covered by the authorized task.

## Phase 4: Quality Gate (Pre-removal)

Run inline validation:

```bash
pnpm type-check
pnpm build
```

- If both pass → proceed to removal
- If fail → report to user, exit

---

## Phase 5: Removal Loop

**For each priority** (critical → high → medium → low):

1. **Check if dead code exists** for this priority
   - If zero → skip to next priority

2. **Update TodoWrite**: mark current priority in_progress

3. Record the affected findings and fix evidence on the authorized Honey task.

4. **Invoke dead-code-remover** via Task tool:

   ```
   subagent_type: "dead-code-remover"
   description: "Remove {priority} dead code"
   prompt: |
     Read dead-code-report.md and remove all {priority} priority dead code.

     For each item:
     1. Backup file before editing
     2. Remove dead code
     3. Log change to .tmp/current/changes/cleanup-changes.json

     Generate/update: dead-code-cleanup-summary.md

     Return: count of removed items, count of failed removals, list of removed item IDs.
   ```

5. **Quality Gate** (inline):

   ```bash
   pnpm type-check
   pnpm build
   ```

   - If FAIL → report error, suggest rollback, exit
   - If PASS → continue

6. Record the affected findings and fix evidence on the authorized Honey task.

7. **Update TodoWrite**: mark priority complete

8. **Repeat** for next priority

---

## Phase 6: Verification

After all priorities cleaned:

1. **Update TodoWrite**: mark verification in_progress

2. **Invoke dead-code-hunter** (verification mode):

   ```
   subagent_type: "dead-code-hunter"
   description: "Verification scan"
   prompt: |
     Re-scan codebase after cleanup.
     Compare with previous dead-code-report.md.

     Report:
     - Dead code removed (count)
     - Dead code remaining (count)
     - New dead code introduced (count)
   ```

3. **Decision**:
   - If dead_code_remaining == 0 → Phase 7
   - If iteration < 3 AND dead_code_remaining > 0 → Go to Phase 2
   - If iteration >= 3 → Phase 7 with remaining items

---

## Phase 7: Report Findings and Verification

Submit the authorized Honey task for review after scoped verification. Comment with fixed and remaining findings, residual priorities and verification evidence. Link any follow-up proposals and the report.

## Cleanup Health Check Complete

**Iterations**: {count}/3
**Status**: {SUCCESS/PARTIAL}

### Results

- Found: {total} dead code items
- Removed: {removed} ({percentage}%)
- Remaining: {remaining}

### By Priority

- Critical: {removed}/{total}
- High: {removed}/{total}
- Medium: {removed}/{total}
- Low: {removed}/{total}

### Honey Tasks

- Created: {count}
- Submitted for review: {count}
- Remaining: {count}

### Validation

- Type Check: {status}
- Build: {status}

### Artifacts

- Detection: `dead-code-report.md`
- Cleanup: `dead-code-cleanup-summary.md`
```

Update the in-session checklist and follow the repository delivery policy.

## Error Handling

**If quality gate fails**:

```
Rollback available: .tmp/current/changes/cleanup-changes.json

To rollback:
1. Read changes log
2. Restore files from .tmp/current/backups/
3. Re-run workflow
```

**If worker fails**:

- Report error to user
- Suggest manual intervention
- Exit workflow

If Honey is unavailable, report the access gap and keep the findings in the local report until the existing tracker can be reached.
