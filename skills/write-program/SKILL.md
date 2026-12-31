---
name: write-program
description: Write a new strength training program in SMYS (showmeyoursheet), or turn one from a spreadsheet, photo or notes into a SMYS program. Use when someone wants a training plan, workout program or block they can follow and log in SMYS.
---

# Write a program

## 1. Find out what it's for

Use what the person already said. Ask for what's missing, in one message:

- the goal, such as a stronger squat, muscle or general strength
- how many days a week, and how long a session may take
- the equipment they have
- how long they've been lifting, and their best lifts if they know them
- how many weeks

If they're in a hurry, choose sensible defaults and say which. If they already have a program written down, ask only about what can't be read in it, and keep it as it is.

Don't ask for medical history. If they mention pain, an injury or a condition, suggest a professional looks at it first, and don't write the details into the program.

`list_programs` shows what they already have, and `list_sessions` what they really lift. Look when it would change the plan.

## 2. Draft it

- Look up all the exercises at once with `search_exercises`. A program can only have exercises from that list. If one isn't there, offer the closest match.
- Give each exercise its sets, its amount and how hard to go: `effort_percent` for a percentage of their best, or style `rpe` with `target_rpe`. Give a `weight` only when they name one or their log shows it; without it, training starts from what they lifted last time. In a complex, each lift has its own.
- Make the weeks progress in a way you can explain in one sentence, with an easier week when the program is long enough to need it.
- Put moves that open every session in the program's `warm_up`, not in each day.

Show the plan before saving: a table for one week, and how the other weeks differ. Ask if they want changes.

## 3. Save it

Once they agree, send the whole program in one `create_program` call. Use `repeat` for weeks that are exactly the same.

A new program can be read by anyone with its link, with the training logged on it. Say so, and set `private` if they'd rather keep it to themselves.

Then give the link, and offer to make it their active program with `activate_program`. That pauses the one they're training now, so don't do it without asking.

## Changing it later

Get the ids with `get_program`, then use `edit_program`, which never removes anything. `remove_from_program` does: say what will go, and wait for a yes. Only set `delete_logs` after telling them which training they would lose.
