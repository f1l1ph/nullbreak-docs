---
name: background-agents-commit-incrementally
description: Background Agent-tool subagents in nullbreak get killed by session teardown before committing — make them commit incrementally or run long tasks in-session
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 611414ff-aede-4f8e-a02a-ef13b0c2cba7
  modified: 2026-08-28T03:42:21.873Z
---

On 2026-08-28 (Q-51), a background nullbreak-physicist agent was killed by
session teardown TWICE before committing anything; only an on-disk script
survived, its transcript work (lit search, report draft) was lost both times.
The herdr autopilot recycles Claude Code sessions, which tears down in-process
background agents — same family as the repo's T1-02/T1-06 dispatcher
incidents. Also: this box has 3.7 GB RAM — large vectorized numpy arrays
(e.g. a 900×300k KK integrand ≈ 2.2 GB) OOM-kill silently (rc=137); block
such loops.

**Why:** work that lives only in an agent's transcript is lost on teardown;
files and commits survive.

**How to apply:** for multi-hour [[parallelism-policy]] subagent tasks in
nullbreak, instruct the agent to commit deliverables incrementally (script
first, then report) or write intermediate findings to disk early; for tasks
already interrupted twice, salvage the on-disk artifacts and finish
in-session rather than re-dispatching into the same failure mode.
