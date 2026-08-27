# MyFitnessPal — Security Testing Notes

*Program:* Bugcrowd Managed Bug Bounty
*Date:* August 23, 2026
*Researcher:* rk-security26
*Methodology:* Dual-account access control testing (manual)

---

## Test 1: Private Food Diary Access (BOLA / IDOR)

*Setup:*
- Account A set food diary sharing to "Private"

*Attack Steps:*
1. Account B (non-friend, incognito session) accessed:
   https://www.myfitnesspal.com/food/diary/<username_A>

*Expected:* Access denied
*Observed:* "This Food Diary is Private"
*Result:* ✅ SECURE — access control enforced

---

## Test 2: Locked Diary — Stale Key Invalidation

*Setup:*
- Account A set diary to "Locked with a key" (key = KEY_1)

*Steps:*
1. Account B entered KEY_1 → access granted (expected)
2. Account A changed key to KEY_2
3. Account B re-submitted KEY_1

*Expected:* Old key rejected
*Observed:* "Invalid password." — stale key invalidated
*Result:* ✅ SECURE — key rotation enforced

---

## Pending Tests
- [ ] Friends Only setting vs non-friend account
- [ ] Profile page information disclosure
- [ ] API-level IDOR via Burp Suite
- [ ] Mail (user messages) object-level access control
- [ ] 
## Test 4: Forced Browsing — Diary Settings
*Steps:* Account B accessed /account/diary-settings
*Observed:* B's own settings rendered (session-based, no ID param)
*Result:* ✅ SECURE

## Test 5: Private Recipe IDOR
*Setup:* Account A created private recipe (ID: 242740440780093)
*Steps:* Account B accessed /recipe/view/<ID>
*Observed:* Redirect to /recipe/box — "problem retrieving recipe"
*Result:* ✅ SECURE — object-level control enforced
---

## Evidence
## Test 6: Stored XSS via Message Body
*Setup:* A sent B: <img src=x onerror="document.title='XSS-RK'">
*Observed:* Payload escaped in sender view; not delivered (Obs 1)
*Result:* ✅ SECURE — output encoding enforced

## Test 7: Message IDOR (Sequential IDs)
*Steps:* B accessed /messages/show/232793675 & 232790000
*Observed:* Redirect to own inbox; no disclosure
*Result:* ✅ SECURE — authorization enforced

## Observation 1: Message Non-Delivery
A→B messages show in Sent but never arrive (anti-spam
shadow filtering on new accounts). Not a vuln — reference note.

## API Recon Notes
- POST /api/services/messages/new (JSON + Captcha-Token)
- HSTS, nosniff, X-XSS-Protection present; Cloudflare WAF

## Session Summary
7 tests | 0 vulns | 7 secure
Next: Burp API mapping, Friends flow logic, profile disclosure
## Test 8: Host Header Injection (Password Reset Poisoning)
*Endpoint:* POST /api/account/password_reset?operation=initiate
*Injected:* X-Forwarded-Host, X-Host, X-Forwarded-Scheme
*Observed:* 202 Accepted; reset email link redirected via
SendGrid to myfitnesspal.com only
*Result:* ✅ SECURE — link generation not host-header driven

## Test 9: Reset Token Reuse
*Steps:* Used reset link once, then re-opened same link
*Observed:* "Request has expired or is invalid"
*Result:* ✅ SECURE — single-use token enforced

## Recon Notes
- Reset tokens delivered via SendGrid click-tracking (upn=)
- No token in URL — cookie/session-bound reset flow
- NextAuth stack detected (__Host-next-auth.csrf-token)
- ## Subdomain Recon (passive — hackertarget)
In-scope assets found:
- api / identity-api / inbox-api / fitness-session-api
- image-assets.integ.* (CloudFront signed URLs)
- link2/3.brazestaging.* (staging)
Out of scope (avoid): community., community-stage.

## API Docs Recon (myfitnesspalapi.com/docs — browse only)
- OAuth2: /oauth2/auth | /oauth2/token | /oauth2/revoke
- GET/PATCH /users/:userid | /diary/ CRUD | /subscription/
- Legacy V1 actions documented (possibly live):
  fetch_user_info, get_food_summary, subscribe_to_user_updates

## Unauthenticated API Checks
- GET /user/1 → 404 (legacy 2006-16 Rails footer)
- GET /profile/diary → Cloudflare challenge
- Result: No unauth exposure; OAuth required

## NEXT SESSION PLAN
1. Android + Burp: intercept MFP app → extract OAuth token
2. BOLA: GET/PATCH /users/:userid with Account B token
3. Subscription/premium abuse tests
4. ## OAuth / Mobile API Recon
- Docs examples use placeholders; no client_id leak
- GitHub code search: no live credentials found
- API confirmed private; strict registered redirect_uri
- Public OpenAPI/AsyncAPI specs exist (api-evangelist/myfitnesspal)
- Legacy v1 API historically password-based (Stanford wearipedia)

## Mobile Interception Attempt
- Topology: phone hotspot ↔️ laptop (listener *:8080 OK)
- BLOCKER: Android 15 (HiOS 16) apps reject user-installed CA;
  requires rooted device/emulator → deferred

## Roadmap (Next Sessions)
1. APK static analysis (APKMirror → unzip → grep client_id/keys)
2. Rooted device or emulator for dynamic interception
3. Web logic: Check-In, Profile disclosure, Friends flow,
   username enumeration on forgot-password
- screenshots/test1-private-diary.png
- screenshots/test2-invalid-key.png
