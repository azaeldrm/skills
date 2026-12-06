---
name: generate-state
description: Write a one-off snapshot of the repository's current state (structure, schema, API surface, recent deltas) for a human reader or a handoff. Only when the user explicitly asks for a state snapshot; no other skill runs it.
---

A state snapshot restates what the code already says, so it goes stale with every commit and agents rarely open it. Write one only when the user asks, for a reader who can't easily inspect the repo (a handoff, a review, a planning session).

1. Ask where it should go. Default to the Knowledge Base effort folder (`Knowledge Base/<project-name>/<version>/STATE.md`), not the repo. If the repo already tracks a `docs/STATE.md`, update that file instead and replace its content rather than appending to it.
2. Build it from the code, not from older docs: the real file tree, models or migrations, routes, and dependency manifests.
3. Cover what exists now, plus the current and previous effort's deltas as conclusions (root cause, what was rejected, known gaps), each linked to its KB version folder. Drop anything older.
4. Leave out anything `CLAUDE.md` states, and any rules or gotchas. Those are normative and belong in `CLAUDE.md` or in checks.
5. Put the generation date and commit at the top, so readers can tell how stale it is.
