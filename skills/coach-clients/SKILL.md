---
name: coach-clients
description: Help a coach who uses SMYS (showmeyoursheet) follow their clients' training, write or change a client's program, and send a program update to several clients. Use when someone asks about their clients, a client by name, or updating clients' programs.
---

# Coach clients

`list_clients` gives each client's username and how far they are. Only people who accepted the coach's invite in SMYS are there; inviting is done in the app. If two clients could be meant, ask which.

Everything about a client stays between them and their coach. Use only what the question needs, and don't bring one client's training into another's program or note.

## See how it's going

Use `list_sessions` with `client`. For an overview, say for each client what they did, what they missed and what stands out, with dates. Say what the logs show rather than guessing at reasons.

## Write for one client

- New: find out the goal, days, equipment and level, show the plan, then use `create_program` with `client`.
- From one of the coach's own programs: `copy_program` with `client`.
- Change it: `get_program` for the ids, then `edit_program`.

The program belongs to the client, who sees changes right away. Show the coach what will change, and wait for a yes.

Don't write a client's medical details into programs or notes.

## Update several clients at once

This is for programs the coach copied for clients.

1. Change the coach's own program with `edit_program`.
2. Call `preview_program_update` and tell the coach what changed, who would get it, and which sessions stay as they are because the client finished or changed them.
3. Agree on who gets it, and on the note they'll read.
4. Only then call `send_program_update`, with only the copies they agreed to. It can't be taken back.
