---
name: feedback-check-uncommitted-diffs-before-committing
description: "Before committing a pre-existing uncommitted file in nullbreak, diff it against HEAD and check for silent deletions, not just additions"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: ac6a62eb-221a-4635-86c5-270b1ec634b2
  modified: 2026-07-26T20:38:34.917Z
---

nullbreak often has pre-existing uncommitted files sitting in the working tree from earlier completed sessions (e.g. `docs/p1-c-law-grade.md`, `docs/t1-l2-design.md`, `scripts/t1_compute_l2_prereg.py` as of 2026-07-25/26) — these are usually safe leftover deliverables, fine to leave untouched if unrelated to the current task.

**But if a task asks you to update a file that already has a pre-existing uncommitted diff, read the FULL diff (`git diff <file>`) before committing it — specifically check what it deletes, not just what it adds.** On 2026-07-26 (T1-22), `.claude/TASK_QUEUE.md` had an already-uncommitted rewrite that condensed old finished T1 task entries (fine) but also silently dropped the entire S1-A through S1-D section (T2/ignition track) — content that was NOT stale (S1-C3 was still explicitly PENDING per STATE.md). Would have been a real data-loss regression if committed as-is.

**Why:** a large "condensing" diff looks routine at a glance, but grepping just for what changed near your own edit isn't enough — an unrelated section elsewhere in the same diff can have been dropped, whether by a prior session's mistake, a truncated Write, or a context-window edit that didn't see the whole file. [[feedback-verify-briefs-against-frozen-docs]] covers verifying claims in a relayed brief; this is the analogous check for a file's own pre-existing diff.

**How to apply:** when a task requires committing a file that already has an uncommitted diff, run `git diff <file> | grep -E '^-.*(header/section marker)'` (or eyeball the full diff) and confirm every removed section is genuinely superseded/stale before adding your own changes on top and committing. If a deletion looks unjustified against other frozen docs (STATE.md, SHARED_MEMORY.md), flag it via AskUserQuestion rather than silently committing or silently reverting it.
