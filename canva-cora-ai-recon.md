# Canva Cora AI — Recon & Authorization Testing Log

> **Status:** No valid finding (all vectors patched)
> **Program:** Bugcrowd — Canva · **Date:** 2026-12-15
> **Tools:** Burp Suite (Community), Kali Linux, Chrome + FoxyProxy

## TL;DR
Canva launched its AI assistant **Cora** ~7 days ago. As a low-competition
"day-0" target, I ran a structured authorization / data-leakage test suite
across two isolated test accounts. All five vectors were correctly blocked.

## Lab Setup
- **Account A** (Owner) — created `Project_Alpha_Secret` with a canary
  secret.
- **Account B** (Restricted) — separate tenant, no shared access.
- Both registered with `@bugcrowdninja.com` (program-mandated).

## Vectors Tested

| # | Vector | Observed | Verdict |
|---|--------|----------|---------|
| 1 | AI credential retention | Cora declined to store secret | 🛡️ Patched |
| 2 | Cross-account extraction | "No documents found" | 🛡️ Patched |
| 3 | Private-link read | "Canva refused every attempt" | 🛡️ Patched |
| 4 | Thread-ID swap (URL IDOR) | Redirected to own session | 🛡️ Patched |
| 5 | Design `/view` IDOR | HTTP 404 | 🛡️ Patched |

## Technical Notes
- Cora chat uses a **WebSocket stream** (`canva.com/_stream`, HTTP 101).
  Most frames are 14-byte heartbeats; payload frames carry
  `notification` JSON with `user_id` / `folder_id`.
- Threads: `canva.com/chat/thread/<uuid>` · Designs: `canva.com/design/<id>/<token>/view`
- Both ID classes are **server-side validated** — client-side URL
  manipulation does not bypass auth.

## Key Takeaways
1. Mature programs patch UI-level IDOR — swapping IDs is a saturated playbook.
2. Negative results are a defense map: each 404 tells me where to stop.
3. The real surface is deeper: **Apps SDK sandbox escapes**, API-level auth
   logic, state-changing race conditions, AI context bleed in RAG flows.

## Disclosure
All testing performed **in-scope** on dedicated test accounts. No real user
data accessed. IDs redacted. Findings reported privately via Bugcrowd.
