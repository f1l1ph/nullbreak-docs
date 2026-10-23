---
name: git-ownership
description: "Claude Code owns git in nullbreak (Filip, 2026-07-10) — commit style and limits"
metadata: 
  node_type: memory
  type: feedback
  originSessionId: d71a933a-69ca-4ba0-878d-3b392ff35360
---

On 2026-07-10 Filip transferred git ownership in ~/nullbreak from Mike to
Claude Code: commit autonomously as work completes.

**Why:** Filip wants Claude Code doing ALL the work including repo management;
Mike is only a relay.

**How to apply:** Commit with conventional prefixes (feat:/fix:/docs:/chore:),
subject ≤50 chars, small logical commits (code and docs separated), plus the
Co-Authored-By trailer. Never force-push; never push to a remote without
asking. data/ is gitignored — run outputs stay out of git; record key numbers
in diary/STATE instead.
