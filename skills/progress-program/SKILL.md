---
name: progress-program
description: Review the training someone logged in SMYS (showmeyoursheet) and adjust their program from it, or log a session they describe. Use for questions about progress, stalls or missed sessions, for planning next week, and for writing down what was lifted.
---

# Progress a program

## Look at what happened

1. `get_next_session` shows where they are in the active program and what they lifted last time.
2. `list_sessions` shows the sets they logged. Narrow it by `program`, `exercise` or `since`. `get_session` compares one session with its plan.
3. `get_program` shows the weeks ahead, with the ids needed to change them.

Say what the logs show, with dates and numbers, before saying what you'd change. Keep what was logged apart from what you conclude. A session that isn't there wasn't logged, which doesn't mean it wasn't done, so ask.

## Suggest the change

Base it on what they did, not only on what was planned:

- All sets done and not too hard: a small step up in weight, reps or sets.
- Sets missed, or much harder than planned: hold, or step back a little.
- The same lift stuck for several sessions: change one thing, and say why.
- Sessions missed: go on from where they were. Don't squeeze them into the next week.

If they mention pain, suggest a professional rather than working around it.

Show the change as before and after, and wait for a yes. Then use `edit_program` for weeks that exist, or `copy_week` followed by `edit_program` to add new ones. Leave the weeks that were already trained as they are. Give the link when it's saved.

## Log a session

Only log what the person says they did. Never fill in sets from the plan.

1. Find the session with `get_next_session`, or with `get_program` if it was another day.
2. If the day, the weight unit, or which sets were done isn't clear, ask.
3. Save it with `log_sets`. Use `done_instead` when they did another exercise.
4. Read back what was saved.

An exercise already logged that day is refused. To correct it, find the log with `get_session` and use `update_log`, which replaces all of its sets, so send every one. `remove_log` deletes a log and its comments for good: ask first.
