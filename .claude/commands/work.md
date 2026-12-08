---
description: Find and work on MC-2 tasks in Honey Badger Tasks
argument-hint: "[--agent claude|codex|gemini] [--ab|--all] <honey-task-id or task description>"
---

Use `honey-tasks` and follow the task workflow in `AGENTS.md`.

- With no dispatch flag, work on the authorized task in the current session. A bare description can be proposed in Honey triage. Dispatching proposed work requires approval.
- `--agent claude|codex|gemini` requests a specific runtime. `--ab` requests Claude and Codex. `--all` requests Claude, Codex and Gemini. These flags used a Gastown transport that required a local Bead. When the current runtime offers no documented Honey-compatible dispatch for the requested selection, report that limitation before claiming or creating work. Leave the existing task status as it is.

1. Call `boards_list` to locate Development. Call `tasks_list` on Development. Filter by status as needed and paginate. Match `component:mc2` or explicit MC-2 affiliation following `AGENTS.md`.
2. Use `task_get` to read a selected task and its dependencies. Use `task_update` with `in_progress` when starting authorized work.
3. For a new proposal, call `task_create` on Development with a title starting with `[MC-2]`. New proposals enter `triage`.
4. After verification, move completed work to `in_review` and add a short `task_comment` with the result and verification. The owner manages completion (Done), boards, and access.

<details>
<summary>Archived Gastown dispatch procedure</summary>

This dispatch procedure relied on a second task queue. The reference below explains earlier rigs. Use the Honey workflow above for MC-2.

Dispatch a task to a Gastown AI agent. This is the primary way the user gives work to AI polecats.

**Important**: Always set `export PATH="/home/me/go/bin:/home/me/.local/bin:$PATH"` and `cd ~/gt` before running `gt` commands.

**What you must do:**

1. Determine the rig name:

   ```bash
   RIG=$(basename "$(git rev-parse --show-toplevel)")
   ```

   Verify the rig exists: `gt rig list | grep -q "$RIG"`. If not found, tell user to run `/onboard` first.

2. Parse `$ARGUMENTS`:
   - `--agent <name>` — use specific agent (claude/codex/gemini). Default: claude
   - `--ab` — A/B test: dispatch to claude AND codex in parallel
   - `--all` — dispatch to all 3 agents (claude, codex, gemini) in parallel
   - Everything else is the task description

3. Create a bead for the task:

   ```bash
   cd ~/gt/$RIG/mayor/rig && bd create --title "<task description>" --type task
   ```

   Extract bead ID from output (format: `PREFIX-xxx`).

4. Sling the bead to polecat(s):

   **Single agent (default):**

   ```bash
   cd ~/gt && gt sling <bead-id> $RIG --agent <agent>
   ```

   **A/B test (--ab):** dispatch same bead to 2 agents, each gets its own polecat:

   ```bash
   cd ~/gt && gt sling <bead-id> $RIG --agent claude --merge=local
   cd ~/gt && gt sling <bead-id> $RIG --agent codex --merge=local
   ```

   **All agents (--all):** dispatch to all 3:

   ```bash
   cd ~/gt && gt sling <bead-id> $RIG --agent claude --merge=local
   cd ~/gt && gt sling <bead-id> $RIG --agent codex --merge=local
   cd ~/gt && gt sling <bead-id> $RIG --agent gemini --merge=local
   ```

   Note: `--merge=local` keeps changes on feature branches so user can compare results.

5. Show convoy status:

   ```bash
   cd ~/gt && gt convoy list
   ```

6. Report to user: bead ID, which agent(s) assigned, convoy status.

**Examples:**

```
/work Fix the login validation bug
  Single agent (claude): creates bead, slings to polecat

/work --agent codex Refactor the auth module
  Specific agent: slings to codex polecat

/work --ab Optimize database queries
  A/B test: claude + codex work in parallel on same task

/work --all Implement dark mode
  All 3 agents work in parallel, user picks best result
```

**Error handling:**

- If `bd create` fails, show the error and stop
- If `gt sling` fails, show the error but keep the bead (user can retry with `gt sling <id> $RIG`)
- If no task description provided, ask the user what they want to work on
- If rig not found, tell user to run `/onboard` first

</details>
