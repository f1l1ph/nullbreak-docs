---
name: context-cap-250k
description: "Filip's hard rule (2026-07-22): at 250k tokens of context, /clear immediately — sessions must always be resumable from files"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 8152d000-f17b-42e8-8787-2e3866db8489
---

Filip (2026-07-22, via relay): if the session's token count hits 250k, /clear immediately and start fresh. Hard rule — never let context accumulate.

**Why:** long contexts degrade and cost; the repo's file-based state (STATE.md, .claude/TASK_QUEUE.md, .claude/SHARED_MEMORY.md, diary/) is the source of truth, not the conversation.

**How to apply:** work so that /clear is always safe — commit deliverables promptly, keep SHARED_MEMORY/TASK_QUEUE current as work lands (not at session end), instruct subagents to commit their own outputs, and never hold important findings only in conversation. On a fresh session: read STATE.md first (it wins conflicts), then TASK_QUEUE.md and SHARED_MEMORY.md. See [[parallelism-policy]].
