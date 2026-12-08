# MC-2 Tasks

Use the Honey Badger Tasks workflow in `AGENTS.md`.

1. Call `boards_list` to locate Development. Call `tasks_list` on Development. Filter by status as needed and paginate. Match `component:mc2` or explicit MC-2 affiliation following `AGENTS.md`.
2. Use `task_get` to read a selected task and its dependencies. Use `task_update` with `in_progress` when starting authorized work.
3. For a new proposal, call `task_create` on Development with a title starting with `[MC-2]`. New proposals enter `triage`.
4. After verification, move completed work to `in_review` and add a short `task_comment` with the result and verification. The owner manages completion (Done), boards, and access.

Invoke with `/tasks` or ask to see the MC-2 queue. Show the total, title, status and priority for each eligible task. Distinguish unassigned, blocked and ready work. Open a selected task by its Honey ID. An incoming report can be linked in the description of an existing task or proposed in Honey triage when new work is needed.
