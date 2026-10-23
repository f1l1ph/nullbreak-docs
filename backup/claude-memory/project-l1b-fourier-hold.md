---
name: project-l1b-fourier-hold
description: "L1b Fourier-profile CMA search is on hold — conflicts with a frozen 2026-07-21 verdict that it's dominated 3.4x by the trapezoid family"
metadata: 
  node_type: memory
  type: project
  originSessionId: 88e7d45b-975d-4ce2-9009-233a5cc29a2e
  modified: 2026-07-31T13:51:18.921Z
---

On 2026-07-23 Filip sent a "Simulationist mission brief" (via Mike)
whose item 2 asks to design+launch an L1b Fourier profile (K≤5) CMA
search after run-002, citing "square-wave beats trapezoid by ~3.7x per
PFA."

This conflicts with `docs/t1-l1b-design.md` (T1-15, frozen and
committed 2026-07-21): the K≤5 Fourier family's PFA ceiling is
[202,207] (K=2 certificate, nesting-bounded), strictly **dominated
3.4× below** the trapezoid family's buildable ceiling (η_pfa=697 at
hod=1.8, f=0.78, α=89.5°, r=5nm — inside the region run-001/run-002
are already searching, [[t1-cmaes-r-nm-bound-mistake]]). T1-15's
explicit verdict was "do not run the L1b CMA search" and redirected
that budget to (i) grading the measured PFA-fraction law against
run-001's own deep evals for free, (ii) the L2 two-plate track. The
brief's "3.7×" figure looks like it's citing an idealized
infinite-harmonic square wave, not the K≤5/fab-constrained family an
actual L1b search would reach.

**Why:** T1-15 is a careful, derived, frozen prereg (not a guess) —
overriding it needs an explicit informed decision from Filip, not
silent compliance with a possibly-stale instruction.

**How to apply:** L1b work is HELD as of 2026-07-23 pending Filip
confirming he's seen T1-15's numbers and still wants to override them,
or clarifying the "3.7×" source. Flagged back via STATE.md and
SHARED_MEMORY.md same day. Check those files for the latest ruling
before starting any L1b work — this memory may be stale by the time
you read it.

**Update 2026-07-31:** Filip's new [[feedback-claude-decides-judgment-calls]]
directive (Claude rules on scientific/QC judgment calls directly rather
than waiting indefinitely) plausibly applies here too — this hold has
sat open since 2026-07-23 with no resolution. Worth explicitly ruling
on next time this comes up, rather than continuing to defer: T1-15's
frozen prereg numbers (η_pfa 202-207 vs 697) are strong, derived
evidence, not a guess, so the presumption should favor keeping the
SKIP verdict unless the brief's "3.7×" claim can be traced to a
specific concrete source.
