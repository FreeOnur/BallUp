# Security requirements

As of 31.12.2026 · Level L · Each requirement: ID · requirement · source (threat / decision / standard) · test. OWASP ASVS 5.0.0 IDs are looked up and added per module, not written from memory. Status is tracked in the issues.

## General

| ID | Requirement | Source | Test |
|---|---|---|---|
| SEC-GEN-01 | Deny by default: every endpoint needs explicit auth + role + object check | API5 | Every endpoint in OpenAPI has a permission test |
| SEC-GEN-02 | The app is never trusted; all checks happen on the server | Boundary 1 | Negative API tests without the app |
| SEC-GEN-03 | `user_id`, role and age always come from token/DB, never from the request | CI-T2, CI-E3 | Foreign `user_id`/`role` in body is ignored |
| SEC-GEN-04 | Secure by default: anything < 80 % of users need is off by default | CIS Secure by Design | Default review before release |

## Login and sessions

| ID | Requirement | Source | Test |
|---|---|---|---|
| SEC-AUTH-01 | Argon2id + salt + pepper; pepper only on the server | ADR 0010 | Hash ≠ plaintext, pepper not in DB |
| SEC-AUTH-02 | Breached/very common passwords rejected; long passphrases allowed | LO-S2, NIST SP 800-63-4 | "Password123" rejected |
| SEC-AUTH-03 | Login rate limit per account **and** per IP/device; bot check after X failures; slow down, don't lock out | LO-S1, LO-S2 | 20 failures → 429/bot check, real user can still sign in |
| SEC-AUTH-04 | Email sign-up active only after code confirmation (6 digits, 10 min, limited attempts) | SD-006 | Login before confirmation fails |
| SEC-AUTH-05 | Same answers for login/sign-up/reset whether or not the email exists | LO-I1, SD-006 | Same text and timing |
| SEC-AUTH-06 | Reset link single-use and short-lived; reset ends all sessions + notice mail | LO-S3 | Second use fails, old refresh tokens invalid |
| SEC-AUTH-07 | Google/Apple ID tokens: signature, issuer, audience, expiry verified | AN-7, EX-T1 | Wrong audience → 401 |
| SEC-AUTH-08 | Access token 15 min; refresh token rotated, stored as hash, expires after 30 days inactivity | Notion Security | Expired token → 401 |
| SEC-AUTH-09 | Reuse of an old refresh token ends all sessions | Notion Security | Old token → all sessions gone |
| SEC-AUTH-10 | Notice on login from a new device; login anomalies detected | CH-S1 | New device → mail/push |
| SEC-AUTH-11 | 2FA optional for users, mandatory for mods/admins | SD-006 | Mod without 2FA cannot use mod functions |
| SEC-AUTH-12 | Re-authentication before sensitive actions (change email/password, delete account, payment) | OWASP Mobile Cheat Sheet | Without fresh auth → 403 |

## Authorization

| ID | Requirement | Source | Test |
|---|---|---|---|
| SEC-AUTHZ-01 | Every object checked per request; foreign ID → 404 | CI-E1, API1 | Check-in/game/chat with foreign ID → 404 |
| SEC-AUTHZ-02 | Mod/admin functions check the role on the server | CI-E2, CH-E1, API5 | Normal user on mod endpoint → 403 |
| SEC-AUTHZ-03 | In/Update schemas never contain `role`, `user_id`, `is_verified`, `birthdate` (except sign-up) | CI-E3, PR-T1, API3 | Field ignored / 422 |
| SEC-AUTHZ-04 | Out-schemas per view, only needed fields | CI-I2, API3 | Public profile has no birthdate, no email |
| SEC-AUTHZ-05 | Admin functions not on the public API, only via Tailscale | SD-007 | Admin path not reachable from outside |

### Permission matrix (role × object × action)

| Object / action | Guest | User under 18 | User 18+ | Mod | Admin |
|---|---|---|---|---|---|
| View verified courts | ✅ | ✅ | ✅ | ✅ | ✅ |
| View unverified courts | ❌ | ❌ | ✅ | ✅ | ✅ |
| Suggest court / report change | ❌ | ✅ (trust score) | ✅ (trust score) | ✅ | ✅ |
| Approve / edit court | ❌ | ❌ | ❌ | ✅ | ✅ |
| Check in | ❌ | ✅ | ✅ | ✅ | ✅ |
| See number of people at a court | ✅ | ✅ | ✅ | ✅ | ✅ |
| See names at a court | ❌ | friends only | friends only (never under 18) | only on report | only on report |
| Friendship adult ↔ under 18 | – | only after a real game | only after a real game | – | – |
| Direct message | ❌ | friends only (with adults: safeguards, SD-008) | friends only (with under 18: safeguards) | – | – |
| Photos in chats | ❌ | only to under 18 | only to 18+ | – | – |
| Game/group chat | ❌ | ✅ | ✅ | read reported | read reported |
| Read reported chats | ❌ | ❌ | ❌ | ✅ (logged) | ✅ (logged) |
| Ban users | ❌ | ❌ | ❌ | ✅ | ✅ |
| Assign roles | ❌ | ❌ | ❌ | ❌ | ✅ (Tailscale only) |
| Release data to authorities | ❌ | ❌ | ❌ | ❌ | ✅ (order + four eyes) |

## Youth protection

| ID | Requirement | Source | Test |
|---|---|---|---|
| SEC-YOUTH-01 | Under 18 not findable in search by adults | SD-001 | Adult searches a teen's name → no hit |
| SEC-YOUTH-02 | Check-in of under 18 visible only to friends under 18, never to adults | SD-001, SD-008 | Adult friend doesn't see it |
| SEC-YOUTH-03 | Adult ↔ under 18: DMs only between friends, no photos/files; notice "You are chatting with an adult"; reported adults cannot message under 18 until resolved | SD-008 (D) | Photo to teen rejected; reported adult's DM rejected |
| SEC-YOUTH-04 | Adult ↔ under 18 friendship only after a confirmed shared game | SD-001 | Request without shared game rejected |
| SEC-YOUTH-05 | Unverified courts invisible to under 18 | SD-005 | Teen doesn't see unverified court |
| SEC-YOUTH-06 | Handles/phone numbers filtered/warned in teen bios and in adult→teen messages | CH-I2, PR-I1 | "snap: xy" → warning/block |
| SEC-YOUTH-07 | Suspicious patterns (many requests/profile views to under 18) go to mods automatically | CH-D1, LI-D1 | 30 requests → mod case |
| SEC-YOUTH-08 | Birthdate only changeable via support | PR-T1 | Update endpoint doesn't change age |
| SEC-YOUTH-09 | Push to under 18 without message text | PU-I1 | Payload has no text |

## Location and privacy

| ID | Requirement | Source | Test |
|---|---|---|---|
| SEC-LOC-01 | Check-in only within the court radius; mock location and plausibility checked | CI-T1 | 5 km away → rejected |
| SEC-LOC-02 | Strangers see only the count; names for friends; ghost mode | SD-002 | Stranger sees no names |
| SEC-LOC-03 | No check-in history for others | CI-I3 | Other user → 404 |
| SEC-LOC-04 | "Courts near me" position not stored/logged, rounded to ~1 km | LI-I1 | Logs contain no coordinates |
| SEC-LOC-05 | One active check-in per user; auto checkout after 30 min without heartbeat | CI-D1 | Second check-in ends the first |
| SEC-PRIV-01 | "Who sees what?" page + teen onboarding | LI-U1 | UI review |
| SEC-PRIV-02 | "Most played courts/times" stats for friends only, under 18 only for self; nicknames in rankings for under 18 | LI-L1 | Stranger doesn't see stats |
| SEC-PRIV-03 | No hardware IDs, no phone number; own UUIDs | CH-S1, Android security tips | Data model review |

## Chat and moderation

| ID | Requirement | Source | Test |
|---|---|---|---|
| SEC-MOD-01 | Deleted messages kept 90 days for moderation, then deleted for good | SD-004 | Job deletes after 90 days |
| SEC-MOD-02 | Reported content frozen until the report is resolved | SD-004 | Offender deletes after report → mod still sees it |
| SEC-MOD-03 | Mods see chats only on report; every access logged (who, what, when, why) | CH-R1 | Access without report → 403; access creates audit entry |
| SEC-MOD-04 | Mods 18+, age-verified, 2FA; reports involving minors need a criminal record certificate for child and youth welfare (Strafregisterbescheinigung Kinder- und Jugendfürsorge) | SD-004 | Process check |
| SEC-MOD-05 | Rate limits on friend requests and messages (stricter for new accounts) | CH-D1 | Over limit → 429 |
| SEC-MOD-06 | Check-in log (server time, device) not deletable by the user | CI-R1 | User deletion keeps mod log until retention ends |

## Uploads and courts

| ID | Requirement | Source | Test |
|---|---|---|---|
| SEC-UP-01 | Upload via signed URL into quarantine, released only after server check | SD-005 | File not reachable before check |
| SEC-UP-02 | Real file type (magic bytes), image re-encoded (removes EXIF/GPS and payloads) | UP-E1, UP-I1 | PHP as .jpg rejected; EXIF gone |
| SEC-UP-03 | Limits: photo ≤ 10 MB, video ≤ 60 s / 100 MB, ≤ 20 uploads/day | SD-005 | 11 MB rejected |
| SEC-UP-04 | Faces on court photos blurred automatically | SD-005 | Test image blurred |
| SEC-UP-05 | Nudity/gore detected automatically → rejected, repeat → ban | SD-005 | Test set |
| SEC-UP-06 | Media: no listing, random names, minors' media only via time-limited links | OB-I1 | Bucket listing denied |
| SEC-CO-01 | Court photos/videos only from the in-app camera with GPS/time | CO-S1, CO-S2 | No gallery upload for courts |
| SEC-CO-02 | Court approval/changes only after review; votes weighted by trust score; change history | SD-005 | New accounts don't count |
| SEC-CO-03 | Opening hours only with photo proof | CO-T1 | Change without photo rejected |

## Games, AI, sync, payments, third parties

| ID | Requirement | Source | Test |
|---|---|---|---|
| SEC-GAME-01 | Result needs confirmation from both sides + check-in at the same court | GA-T1 | One-sided result doesn't count |
| SEC-GAME-02 | Results/ranking/sign-up only with valid app integrity verdict | AN-3 | Without verdict rejected |
| SEC-AI-01 | AI prompt has no other users' data; AI has no write tools; output filtered | AI-T1 | Prompt injection cases |
| SEC-AI-02 | AI quota per user/day + cost alarm | AI-D1 | Over quota → 429 |
| SEC-SYNC-01 | Offline actions with idempotency key; check-ins/results never offline | SY-T1 | Duplicate applied once |
| SEC-PAY-01 | Purchases verified only on the server with Apple/Google (model open) | PA-T1 | Forged receipt → no premium |
| SEC-EXT-01 | Third-party responses validated, timeouts, minimal key scopes | EX-T1, API10 | Bad response → clean error |
| SEC-APP-01 | Minimum version on the server, forced update | APP-T1, ADR 0021 | Old version → 426 |

## Mobile (details per module)

| ID | Requirement | Source | Test |
|---|---|---|---|
| SEC-MOB-01 | Tokens only in Keystore/Keychain; local DB encrypted | AN-2 | MASVS-STORAGE check |
| SEC-MOB-02 | HTTPS only (Network Security Config / ATS) | Android, OWASP | Proxy test |
| SEC-MOB-03 | No personal data in logs; release without debug | Android | Logcat review |
| SEC-MOB-04 | Android components `exported=false` except deep-link activity; deep-link parameters validated | DL-E1 | Manifest review, deep-link fuzzing |
| SEC-MOB-05 | Sensitive data excluded from backups; app preview hidden for chats | Android, OWASP | Backup check |
| SEC-MOB-06 | Home-screen widget shows no private data | WG-I1 | Widget review |
| SEC-MOB-07 | Mapbox token per environment, restricted to package + signature, not in the repo | Android | Secret scan |
| SEC-MOB-08 | Each permission justified (permission matrix) | MASVS-PRIVACY | Review |

## Server, infrastructure, supply chain

| ID | Requirement | Source | Test |
|---|---|---|---|
| SEC-INF-01 | DB/Redis only on the internal Docker network; Redis with password | RD-T1 | External port scan: only 80/443 |
| SEC-INF-02 | API uses a DB user with minimal rights; migrations use their own user | DB-E1 | API user cannot drop tables |
| SEC-INF-03 | Parameterised queries only | DB-T1 | Bandit/Semgrep rule, SQLi tests |
| SEC-INF-04 | Each container gets only its secrets; no root | SE-I1 | `docker inspect` / Trivy |
| SEC-INF-05 | Backups encrypted, key separate; restore rehearsed (measure RTO 4 h); replica failover runbook | DB-I1, SD-009 | Restore and failover drill before release |
| SEC-INF-06 | Admin: Tailscale ACLs, Tailnet Lock, hardware keys, separate admin account, ntfy alert on admin login, admin actions audited | SD-007 | Login alert test |
| SEC-INF-07 | Security headers on website/status (HSTS, CSP), no third-party scripts | WE-T1 | Header scan |
| SEC-SC-01 | Lockfiles, Actions pinned by commit hash; Dependabot; Gitleaks, Bandit, Semgrep, Hadolint, Trivy in CI; critical findings block merge | SC-T1 | CI run with a planted finding |
| SEC-SC-02 | SBOM per image (Syft); signed images (Sigstore); deploy only from two known devices | SC-T2 | Signature check on deploy |
| SEC-SC-03 | 2FA (hardware keys) on GitHub, Docker Hub, Hetzner, Tailscale, Apple/Google consoles, Resend, Mapbox | SD-007 | Account check |

## Legal and operations (before launch)

| ID | Requirement | Source |
|---|---|---|
| SEC-LEG-01 | DPIA, records of processing, processor agreements | LI-C1 |
| SEC-LEG-02 | Clarify CSAM detection/reporting duties, authority requests, Austrian under-14 law | SD-005, SD-003 |
| SEC-OPS-01 | Address for vulnerability reports, answer within one business day | CIS Secure by Design |
| SEC-OPS-02 | Incident response plan with names and order; data breach → authority within 72 h | GDPR, Notion Security |
