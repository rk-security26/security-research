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
- screenshots/test1-private-diary.png
- screenshots/test2-invalid-key.png
