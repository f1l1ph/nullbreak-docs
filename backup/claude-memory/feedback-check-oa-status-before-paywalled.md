---
name: feedback-check-oa-status-before-paywalled
description: Query Unpaywall/OpenAlex for OA status before ever concluding a paper is paywalled
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 4fa9e45e-26e6-475e-9f0c-581f83483d43
  modified: 2026-08-03T08:38:52.341Z
---

Never declare a paper paywalled based on a landing page that shows a
login wall. Query Unpaywall (`api.unpaywall.org/v2/<DOI>?email=...`) or
OpenAlex for OA status FIRST; if it reports OA, fetch the direct
publisher PDF path rather than the article landing page.

**Why:** on 2026-08-03 the *Rivista del Nuovo Cimento* Casimir review
(DOI 10.1007/s40766-026-00079-6) was found to be hybrid open access
under CC-BY, freely downloadable from Springer — after two separate
literature passes had already recorded it as "paywalled, no free
version" and flagged it as a candidate for paid/ILL access. Springer's
`link.springer.com/article/...` landing page redirects through an IdP
cookie wall that renders like a paywall, while
`link.springer.com/content/pdf/<DOI>.pdf` serves the file. The error was
made twice by two different agents because neither ran the OA check.

**How to apply:** the check is one HTTP call and costs nearly nothing —
run it before any "paywalled" verdict, before recommending purchase or
ILL, and before filing an access gap. A landing-page auth wall is not
evidence of a paywall. Note the converse also holds and the check is
trustworthy in both directions: for JAP 134, 093102 Unpaywall returned
`is_oa: false` with empty `oa_locations`, and that closed-access finding
survived scrutiny. Never resort to piracy sites either way; a genuine
negative is a legitimate result. Related: [[feedback-verify-briefs-against-frozen-docs]].
