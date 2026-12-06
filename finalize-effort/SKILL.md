---
name: finalize-effort
description: Wrap up an effort - reconcile the Knowledge Base TASKS.md and SPEC.md with what was built, keep the project's agent instructions current, and open a pull request. Use this skill when all implementation is complete and ready for merge.
---

You are wrapping up the current implementation effort and creating a pull request. Follow these steps in order.

## 1. Establish the true implementation delta

Find the branch this one diverged from (PR base, tracked upstream, or best common ancestor; don't assume `main`) and read the diff from that merge-base to `HEAD`. That diff is the source of truth for what was built.

## 2. Locate the Knowledge Base effort folder

`/srv/homelab/docker/syncthing/data/obsidian-vault/Knowledge Base/<project-name>/<version>/`

- `<project-name>`: `basename $(git rev-parse --show-toplevel)`
- `<version>`: the semantic version in the branch name without a leading `v`; otherwise ask the user.

All planning docs (`STORY.md`, `SPEC.md`, `TASKS.md`, `DISCOVERY.md`, `BUGS.md`) live there for the whole effort. Nothing is archived into the repo.

## 3. Reconcile TASKS.md and SPEC.md

- In `TASKS.md`, mark `[x]` every task the diff completes. Add a final `[x]` step for meaningful work the list never captured.
- In `SPEC.md`, correct anything that no longer matches what was built. Add nothing aspirational.
- If the project's KB has a `BACKLOG.md`, mark this effort's stories done and move open ones forward.

## 4. Turn standing rules into checks, then update the agent instructions

For each new rule or gotcha this effort established:

1. If a lint, type, test or CI script can enforce it, add that check. The check is the documentation; write no prose for it.
2. Otherwise, if a future agent would get it wrong without being told, add one or two lines to `CLAUDE.md` (or `AGENTS.md`).
3. Otherwise, write nothing.

Never add to `CLAUDE.md` what the code or types already state: stack, structure, schema, routes, file inventories. Delete lines this effort made stale or now enforces. Rationale and history go in `DISCOVERY.md`.

## 5. Commit

```text
chore: wrap up <effort name>
```

## 6. Create or update the pull request

Push the branch, then open or update the PR against the base from step 1 with the REST API (not `gh pr create`/`gh pr edit`):

```bash
gh api repos/{owner}/{repo}/pulls -X POST -f title="..." -f head="{branch}" -f base="{base}" -f body="..."
gh api repos/{owner}/{repo}/pulls/{number} -X PATCH -f body="..."
```

Body: `## Summary` (3-5 bullets on what was built) and `## Test plan` (a checklist of verification). No tool or vendor attribution. Project-specific deploy or preview steps belong in that repo's `CLAUDE.md`, not here.
