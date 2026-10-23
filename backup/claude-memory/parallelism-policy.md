---
name: parallelism-policy
description: "Filip's standing order (2026-07-11) — default to parallel subagents and speed; never skip validation"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 95b61c89-3d1c-45db-a58c-e48babd25246
---

Filip (2026-07-11): be aggressive with parallelism. Subagents are cheap — if N workers finish faster, spawn N. Classify tasks by resource profile (CPU vs I/O vs Docker) and parallelize across non-contending pools. Background shells, @agent subagents, and batch/worktree fan-outs are all fair game. (Note: an earlier "spend money over time" clause was Mike's invention, not Filip's — retracted 2026-07-11. Filip remains cost-sensitive per CLAUDE.md.)

**Why:** Sequential 30-min sweeps that could take 6 min block progress.

**How to apply:**
- Compute sweeps on the nullbreak box: 2 CPU cores / 3.7 GB RAM → run 2 concurrent Octave/SCUFF containers (CPU-bound; more than 2 thrashes). Watch RAM headroom.
- Zero-contention work (docs, diary, STATE.md, analysis, plotting, paper drafting) → dispatch to parallel background agents alongside compute.
- Post-processing of a running sweep (QC audits, S3 comparisons) can start on partial results while the sweep continues.
- Correctness is NOT negotiable: QI checks, higher-Ns verification, regression gates stay. Parallelize exploration/generation, never skip validation.

Reinforced by Filip 2026-07-22 (via relay): use Claude Code's built-in subagents for ALL CPU-only work — decompose into independent streams and run them concurrently, don't work linearly. Keep monitors running in the background. Docker work stays strictly serialized (one-container rule); everything else splits. Instruct each subagent to commit its own deliverable (with index-lock retry) so a /clear ([[context-cap-250k]]) never orphans finished work.
