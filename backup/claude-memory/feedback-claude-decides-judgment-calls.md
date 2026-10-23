---
name: feedback-claude-decides-judgment-calls
description: "Filip's 2026-07-31 standing directive: for scientific/QC judgment rulings with an established precedent to reason from, Claude decides and acts directly rather than bouncing the question back via AskUserQuestion"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 15819ab0-5823-4e63-b873-21062af0f107
  modified: 2026-07-31T13:51:00.680Z
---

On 2026-07-31, relayed via Mike as the T1-23 dispatch: "Filip directive
2026-07-31: Claude DECIDES — do not bounce back to Filip. Spaceship
ASAP." Applied directly to ruling on the run-001 G8-FAIL question
(does a marginal G8 mesh-convergence FAIL block downstream use of the
CMA-ES champion) — a question STATE.md/TASK_QUEUE.md had explicitly
logged as "needs a ruling" and left open since 2026-07-28.

**Why:** prior sessions had a strong habit of flagging any open
judgment call back to Filip (see [[feedback-verify-briefs-against-frozen-docs]]
and the 2026-07-26 TASK_QUEUE restore, which used AskUserQuestion for a
data-loss-risk judgment call). That's still right for irreversible/
destructive-risk situations. But for *scientific/QC rulings* — does
this deviation count as a pass, does this result block downstream use,
is this row trustworthy — Filip wants Claude to reason from the
project's own precedent (prior sweep docs, established gate
conventions, decisions/) and rule directly, writing the reasoning down
rather than deferring. The literal "Spaceship ASAP" framing signals
this is about not stalling the project on questions Claude has enough
information to answer itself.

**How to apply:** when a STATE.md/TASK_QUEUE.md entry says "ruling
needed" or "not yet decided" for a scientific/QC/data-interpretation
question (not a destructive action, not a genuine ambiguity about what
Filip *wants*), look for the governing precedent in docs/decisions/
first — this project has consistently ruled the same way on the same
class of question before (e.g. sweep-004→sweep-005 G8-FAIL handling)
— then write a dated decision note in `decisions/` and update
STATE.md/SHARED_MEMORY.md/TASK_QUEUE.md, same as
`decisions/2026-07-31-t1-23-g8-fail-ruling.md`. Still use
AskUserQuestion for genuinely destructive/irreversible risk or
questions about Filip's actual intent that no amount of file-reading
resolves (that class of judgment call is unchanged by this directive).
[[project-l1b-fourier-hold]] is a currently-open example of the older
"held pending Filip" pattern — worth revisiting under this directive
rather than leaving indefinitely open, next time it's touched.
