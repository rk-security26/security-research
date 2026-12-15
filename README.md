# 🔬 Security Research

Hands-on web & API security research — methodology, recon playbooks, and
write-ups (positive *and* negative results). Focus areas: **broken access
control, IDOR, auth flows, and AI/multi-tenant data leakage.**

> *I document how I think, not just what I found. Negative results map the
> defenses; that's half the hunt.*

---

## 📂 Research Index

| Target | Focus | Status | Notes |
|--------|-------|--------|-------|
| **MyFitnessPal** | OAuth, mobile intercept, API auth | 🧪 Tested | [myfitnesspal-notes.md](./myfitnesspal-notes.md) |
| **Canva (Cora AI)** | AI context bleed, thread & design IDOR | 🛡️ Patched | *[canva-cora-ai-recon.md](./canva-cora-ai-recon.md)* |

---

## 🧠 My Methodology (short version)

1. **Map the surface** — docs, JS, API endpoints, roles.
2. **Build an isolated lab** — two+ accounts, multi-tenant, canary secrets.
3. **Test logic, not just tools** — UI IDOR → API IDOR → state changes.
4. **Prove impact** — read is weak; write / cross-tenant / execute is real.
5. **Document honestly** — including what got blocked.

---

## ⚖️ Disclosure

All testing is performed **in-scope**, on dedicated test accounts
(`@bugcrowdninja.com`), with **no real user data** touched. Findings are
reported privately via the program (Bugcrowd / HackerOne). Public write-ups
are redacted and shared for education only.

---

*Built by [Rizwan Khan](https://github.com/rk-security26) — Cybersecurity
Specialist · TryHackMe · Bug Bounty Researcher.*
