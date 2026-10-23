---
name: project-concurrent-claude-sessions
description: "nullbreak sometimes runs multiple Claude Code sessions concurrently (e.g. a tmux session named 'nullbreak') editing the same shared files like .claude/TASK_QUEUE.md — check git diff before committing shared files, don't assume you're the only writer"
metadata: 
  node_type: memory
  type: project
  originSessionId: 15819ab0-5823-4e63-b873-21062af0f107
  modified: 2026-07-31T13:51:10.907Z
---

Observed 2026-07-31 (T1-23 session): while editing `.claude/TASK_QUEUE.md`,
a `git diff` against HEAD showed changes to the T1-ML section that this
session never made — `ps aux` confirmed a second live `claude
--dangerously-skip-permissions` process running inside a separate tmux
session (`tmux new-session -d -s nullbreak`), actively reworking T1-ML
(per its own note in the file: "dispatched manually 2026-07-31 by
Mike"). Both sessions' edits landed in the same file without conflict
because they touched disjoint sections, and the merged result read as
coherent, non-truncated prose.

**Why:** this project's workflow (per CLAUDE.md) dispatches separate
Claude sessions/agents for different tracks (T1 vs T2, different sweep
tasks) that can run in parallel against the same repo, sharing
`.claude/TASK_QUEUE.md`/`STATE.md`/`.claude/SHARED_MEMORY.md` as the
coordination layer. There's no lock — two sessions can legitimately be
mid-edit on the same file at once.

**How to apply:** before committing a shared coordination file (queue,
STATE, shared memory), `git diff` it first and actually read sections
you didn't touch — if unfamiliar content appears, check `ps aux` /
`tmux ls` for another live session before assuming corruption or a
stale read. If the foreign edit reads as coherent and complete (not
obviously mid-write), it's safe to include in your commit alongside
your own — that matches this repo's established pattern of bundling
coincident deliverables from parallel tracks into one commit (see the
2026-07-26 TASK_QUEUE restore precedent). If it looks truncated or
mid-sentence, don't commit it — wait, or flag it instead of guessing.
