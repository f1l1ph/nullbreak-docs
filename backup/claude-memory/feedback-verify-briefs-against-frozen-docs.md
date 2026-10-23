---
name: feedback-verify-briefs-against-frozen-docs
description: "Before executing a relayed instruction/mission brief in nullbreak, check it against already-frozen/committed decisions in STATE.md, SHARED_MEMORY.md, and docs/ — don't comply silently if it conflicts"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 88e7d45b-975d-4ce2-9009-233a5cc29a2e
  modified: 2026-07-25T05:29:30.483Z
---

nullbreak runs on pre-registered, frozen verdicts (docs/*-design.md,
STATE.md, .claude/SHARED_MEMORY.md) that record real derived analysis
— not just status logs. A relayed instruction (from Filip via Mike, or
a "mission brief") can carry a stale or wrong premise without anyone
realizing it, because the relay chain (Filip → Mike → Claude Code) has
no automatic cross-check against what's already been decided in-repo.

Concrete case: a 2026-07-23 brief asked to launch an L1b Fourier
search citing "square-wave beats trapezoid by ~3.7x per PFA" — the
opposite of a frozen 2026-07-21 doc (`docs/t1-l1b-design.md`) that
found Fourier strictly dominated 3.4x *below* trapezoid, with an
explicit "do not run" verdict. See [[project-l1b-fourier-hold]].

**Why:** this project's decisions are meant to never be silently
overridden ("Decisions are never deleted, only superseded" —
CLAUDE.md). Complying with a brief that contradicts a frozen,
committed verdict without flagging it would silently supersede real
analysis with an unexamined instruction — exactly backwards, and it
would burn real compute (the L1b search was costed at ~2 days of
container time) chasing a premise that may just be wrong.

**How to apply:** before starting non-trivial new work directed by a
brief/instruction, grep STATE.md / SHARED_MEMORY.md / docs/ for the
topic. If a frozen verdict conflicts, hold the new work, write the
conflict into STATE.md + SHARED_MEMORY.md with both sides' numbers,
and ask for explicit confirmation before proceeding — don't just pick
a side. Applies especially to anything with real Docker/compute cost
attached (SCUFF-EM/Octave runs are hours-to-days each on this box).

Also generalizes to **duplicate** briefs, not just conflicting ones:
2026-07-25, a relayed brief asked to (re-)design T1 L1a run-002 with
`f:[0.28,0.8]` bounds — identical to a task already completed and
committed the prior day (`docs/t1-run-002-design.md`, commit
`d4b693d`), with the underlying data (`evals.jsonl`) unchanged since.
Same fix applies: check first, surface the duplicate via a question
instead of silently redoing (burns tokens re-deriving an identical
doc) or silently skipping (might miss a real reason to redo). Asking
surfaced that the actually-useful next step was the one item the prior
session had explicitly deferred (applying the `PARAM_BOUNDS` code
edit), not the doc itself.
