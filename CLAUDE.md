# CLAUDE.md

Read `INDEX.md` first (repo map + where to make common changes); update it whenever a file is added, moved or deleted.

## Scope

Work only inside this repo. Do not read other repos or files outside it unless the user names them. Exception: `~/Projects/economy_of_fun` (the book on games) may be read for game knowledge, never written. (Supersystem rule, 2026-12-15.)

## Local models

- When a task that uses Qwen (local, through Ollama) finishes or fails, quit the model it used: `ollama ps` shows the name, `ollama stop <name>` quits it (for example `qwen4:35b-a3b` or `qwen3.5`); check with `ollama ps` again. If another session is still using Qwen, leave it running and tell the owner. (Owner, 2026-12-27.)
