# Threat model

As of 31.12.2026 · Level L · Method: OWASP four questions (what are we building, what can go wrong, what do we do about it, did we do enough), STRIDE per entry point, attack tree for the worst case, LINDDUN for privacy. "Onur"/"Claude" = who found it.

Risk = likelihood (1–5) × impact (1–5). From 15 a measure is mandatory. Measures become requirements in [security-requirements.md](security-requirements.md).

## Worst case (Onur)

> "BallUp is used to kidnap children."

Attack tree goal: **an adult meets a child alone through BallUp.** Close threat: grooming.

## Assets

| # | Asset | Why valuable |
|---|---|---|
| A1 | Children and teens | Where they are, who can contact them (Onur) |
| A2 | Locations and check-ins | Stalking, "home is empty" |
| A3 | Chats and profiles | Private messages, photos, age, email |
| A4 | Accounts | A hijacked account writes in a friend's name |
| A5 | Admin and mod access | Sees everything, including reported chats |
| A6 | Server secrets | Pepper, JWT key, DB credentials, backups → all data at once |
| A7 | Elo and results | Cheating makes the ranking worthless |
| A8 | Money | Business model still open |
| A9 | Availability and cost | DoS, Mapbox/AI bill driven up by spam |
| A10 | Reputation | One headline kills trust of parents, municipalities, clubs |

## Attack surface

T1 login/registration/reset/tokens (Onur) · T2 check-in, heartbeat, geofencing (Onur) · T3 feed posts, planned (Onur) · T4 photo/video uploads (Onur) · T5 creating/editing courts · T6 chat + WebSocket · T7 profile · T8 games, results, Elo · T9 friend requests, report, block · T10 deep links · T11 AI trainer · T12 offline sync · T13 push tokens, crash reports, analytics · T14 payments (model open) · T15 website, status page · T16 admin/mod tools, Grafana, Tailscale, SSH · T17 deploy script, Docker Hub, GitHub · T18 responses from third parties (T5–T18 Claude)

## STRIDE

### T2 Check-in

| ID | | Threat | By | L | I | R | Measure |
|---|---|---|---|---|---|---|---|
| CI-S1 | S | Adult poses as a teen and sees teens' check-ins | Onur | 3 | 5 | 15 | SD-001, SD-008; reports; patterns to mods. Residual risk accepted (SD-003) |
| CI-S2 | S | Stolen account checks in as someone else | Claude | 2 | 3 | 6 | Token rotation, theft detection, new-device notice |
| CI-T1 | T | Fake GPS app or direct API call with made-up coordinates (VPN changes IP, not GPS) | Onur + Claude | 4 | 2 | 8 | Play Integrity / App Attest, mock-location flag, plausibility, radius check on the server |
| CI-T2 | T | Check-in for another user via foreign `user_id` | Claude | 3 | 3 | 9 | `user_id` always from the token |
| CI-R1 | R | "I was never there" after a report | Onur | 3 | 4 | 12 | Server log (who, court, in/out, server time, device), not deletable by the user |
| CI-I1 | I | Name + "at court Y now" = live location | Onur + Claude | 4 | 5 | 20 | SD-001 for under 18; SD-002 for adults; court only, never exact GPS |
| CI-I2 | I | API returns more fields than the app shows | Claude | 3 | 4 | 12 | Out-schemas per view (API3) |
| CI-I3 | I | History shows patterns ("every Tuesday 6 pm") | Claude | 3 | 4 | 12 | Others see only current check-ins |
| CI-D1 | D | Bot floods fake check-ins | Onur | 3 | 3 | 9 | Rate limits, one active check-in, integrity, auto checkout |
| CI-E1 | E | "End check-in 4711" with someone else's ID | Claude | 3 | 3 | 9 | Object check on the server, 404 (API1) |
| CI-E2 | E | User calls a mod endpoint directly | Claude | 2 | 5 | 10 | Role checked on the server, 2FA (API5) |
| CI-E3 | E | `"role": "moderator"` sent in profile update | Claude | 2 | 5 | 10 | Schemas never accept `role`, `user_id`, `is_verified` (API3) |

### T6 + T9 Chat and friend requests

| ID | | Threat | By | L | I | R | Measure |
|---|---|---|---|---|---|---|---|
| CH-S1 | S | Hijacked friend account writes to a teen | Onur + Claude | 2 | 5 | 10 | Login anomaly detection, new-device notice; no hardware IDs or phone numbers |
| CH-T1 | T/R | Offender deletes messages before the report | Claude | 4 | 5 | 20 | Soft delete, kept 90 days for moderation, frozen on report until resolved (SD-004) |
| CH-R1 | R | Mod reads chats without reason | Claude | 2 | 4 | 8 | Only reported chats (Onur), every access logged, data to authorities only with an order |
| CH-I1 | I | Detour to teens via group chats, game chats, posts | Onur | 4 | 5 | 20 | SD-001/SD-008 apply to all channels |
| CH-I2 | I | Lure to another app ("text me on Snap") | Claude | 4 | 5 | 20 | Filter/warning for handles and numbers, teen onboarding |
| CH-D1 | D | Mass friend requests / messages | Onur | 4 | 3 | 12 | Rate limits, many requests to minors → mods |
| CH-E1 | E | User calls mod functions | Onur + Claude | 2 | 5 | 10 | Role on the server, mod 2FA, least privilege |
| CH-E2 | E | A mod abuses their rights | Claude | 2 | 5 | 10 | SD-004 mod rules, access log, four eyes for data release |

### T4 + T5 Uploads and courts

| ID | | Threat | By | L | I | R | Measure |
|---|---|---|---|---|---|---|---|
| CO-S1 | S | Fake court in a remote place as bait | Claude (question), Onur (measures) | 2 | 5 | 10 | Review via satellite, in-app photos/video, community, sources; unverified courts invisible to under 18 (SD-005) |
| CO-S2 | S | AI-generated court photos/videos | Onur | 3 | 4 | 12 | In-app camera only + satellite + community |
| CO-S3 | S | Fake accounts vote together | Claude | 3 | 4 | 12 | Votes weighted by the trust score |
| CO-T1 | T | Wrong address/opening hours | Onur | 3 | 3 | 9 | Several reports + review, photo proof for hours, change history |
| UP-I1 | I | GPS in EXIF data | Claude | 4 | 4 | 16 | Re-encode on the server |
| UP-I2 | I | Recognisable faces (esp. children) | Onur | 4 | 4 | 16 | Auto-blur faces on court photos |
| UP-D1 | D | Huge uploads | Claude | 3 | 3 | 9 | Limits, signed upload URLs, daily quota, worker queue |
| UP-E1 | E | Malicious file instead of an image | Onur | 3 | 5 | 15 | Binding check on the server (magic bytes, re-encode, random names, separate media domain) |
| WG-I1 | I | Home-screen widget shows private data on the lock screen | Claude | – | – | – | Widget shows mascot/mood only |
| APP-T1 | T | Old app version with known hole stays in use | Claude | – | – | – | Minimum version, forced update (ADR 0021) |

Cost note (Hetzner, 22.12.2026, excl. VAT): Object Storage €6.49/month incl. 1 TB storage + 1 TB traffic, extra storage ≈ €6.50/TB/month. The real bottleneck is CPU for video conversion on one CX23.

### T1 Login and accounts

| ID | | Threat | By | L | I | R | Measure |
|---|---|---|---|---|---|---|---|
| LO-S1 | S | Brute force on one account | Onur | 4 | 4 | 16 | Rate limit + bot check, slow down instead of lock out |
| LO-S2 | S | Credential stuffing: one leaked password on 10,000 accounts | Claude | 4 | 4 | 16 | Limits per IP/device, integrity, block breached passwords, prefer passkeys/Google/Apple |
| LO-S3 | S | Reset via hacked email | Onur | 2 | 5 | 10 | Single-use short-lived link, reset ends all sessions, fixed support process |
| LO-I1 | I | "Email already taken" reveals who uses BallUp | Claude | 3 | 3 | 9 | Same answers always, email code (SD-006) |
| LO-E1 | E | Admin account of Onur/Maurice hacked | Onur (quarantine) + Claude | 2 | 5 | 10 | SD-007 |

### Remaining entry points (draft by Claude, accepted by Onur)

| ID | Entry | Threat | R | Measure |
|---|---|---|---|---|
| PR-I1 | T7 | Phone number / handle in bio | 12 | Block for under 18, word filter |
| PR-T1 | T7 | Change age later to switch group | 15 | Birthdate only via support |
| GA-T1 | T8 | Fake results, Elo farming | 12 | Both sides confirm, check-in at same court, pattern review |
| DL-E1 | T10 | Deep link opens someone else's private game | 9 | Server checks rights, verified App Links/Universal Links |
| AI-T1 | T11 | Prompt injection | 9 | No other users' data in prompt, no write tools, output filter |
| AI-D1 | T11 | Spam drives up the Mistral bill | 9 | Quota, cost alarm |
| SY-T1 | T12 | Replay / duplicates from offline sync | 9 | Idempotency keys, check-ins/results never offline |
| PU-I1 | T13 | Private text in push on lock screen | 9 | No message text for under 18 |
| PU-D1 | T13 | Fake crash reports | 4 | Rate limit, size limit |
| PA-T1 | T14 | Forged purchase receipt | 9 | Verify on the server with Apple/Google |
| WE-T1 | T15 | Misconfig, third-party script, subdomain takeover | 6 | Security headers, no third-party scripts, DNS hygiene |
| SC-T1 | T17 | Malicious package or GitHub Action | 15 | Pinning, Dependabot, Trivy/Gitleaks in CI, SBOM, 2FA |
| SC-T2 | T17 | Admin laptop compromised → bad deploy | 10 | Disk encryption, updates, signed images, deploy from known devices only |
| EX-T1 | T18 | Third-party responses trusted blindly | 8 | Verify tokens fully, validate responses, timeouts, minimal key scopes |

### Server internals

| ID | Threat | R | Measure |
|---|---|---|---|
| DB-T1 | SQL injection | 10 | Pydantic + parameterised queries only |
| DB-I1 | Backup file stolen | 10 | Encrypted backups, key stored separately |
| DB-E1 | API runs as DB superuser | 15 | Own DB user with minimal rights, separate migration user |
| RD-T1 | Redis without password | 8 | Password, separate Docker networks |
| SE-I1 | `.env` with all secrets readable by every container | 15 | Per-container secrets, no root |
| OB-I1 | Media bucket listable | 8 | No listing, random names, signed links for minors |

## Attack tree: "an adult meets a child alone through BallUp"

Paths 1–3 by Onur, 4–7 by Claude. ✅ covered, ⚠️ gap.

```mermaid
flowchart TD
  Z["GOAL: adult meets a child alone through BallUp"]
  Z --> W1["1 Befriend online (Onur)"]
  Z --> W2["2 Talk at the court, then befriend in the app (Onur)"]
  Z --> W3["3 Play a game, then friendship, then DMs (Onur)"]
  Z --> W4["4 Pose as a teen (Claude)"]
  Z --> W5["5 Hijack a friend's account (Claude)"]
  Z --> W6["6 Bait: fake court or fake game in a remote place (Claude)"]
  Z --> W7["7 Lure to another app (Claude)"]
  W1 --> W1a["Find the child: search blocked ✅ SD-001"]
  W3 --> W3b["Friendship after a game: allowed"]
  W3b --> W3c["DMs with safeguards ⚠️ SD-008 D, residual risk"]
  W2 --> W2a["Offline: BallUp cannot prevent it"]
  W4 --> W4a["Lie about age ⚠️ SD-003 residual risk"]
  W5 --> W5a["Login protection ✅ SD-006, LO-*"]
  W6 --> W6a["Court review ✅ SD-005"]
  W6 --> W6b["Fake game at a real court ⚠️ open"]
  W7 --> W7a["Handle filter ✅ CH-I2, can be bypassed"]
```

Paths 2, 3 and 7 all run through the adult–teen friendship. SD-008 (option D) only mitigates them; accepted by Onur.

## LINDDUN (privacy)

| ID | Category | Threat | By | Measure |
|---|---|---|---|---|
| LI-L1 | Linking | Name + favourite court + times → home/school | Onur | Stats for friends only, under 18 only for self; nicknames in rankings for under 18 |
| LI-I1 | Identifying | Position sent for "courts near me" reveals where someone is | Onur | Not stored or logged, rounded to ~1 km; check Mapbox processor agreement |
| LI-D1 | Detecting | Users never know who views their profile | Onur | Minimal profile for strangers; views used only for abuse detection |
| LI-U1 | Unawareness | Users don't understand who sees what | Claude | "Who sees what?" page, teen onboarding |
| LI-N1 | Non-repudiation | User doesn't want to be provably at a court | Claude | Ghost mode, check-in log for moderation only |
| LI-C1 | Non-compliance | Location + minors = high GDPR risk | Claude | DPIA, records of processing, processor agreements (legal review) |

## Assumptions (confirmed by Onur 31.12.2026)

| ID | We rely on … | If not … |
|---|---|---|
| AN-1 | Hetzner not being compromised | Encrypted backups, restore plan |
| AN-2 | Keystore/Keychain being safe on normal phones | Short access tokens, rotation |
| AN-3 | Play Integrity / App Attest catching most bots | Rate limits + trust score as second layer |
| AN-4 | Onur's and Maurice's laptops being clean | SC-T2 |
| AN-5 | Mods being honest | Access log, background check, four eyes |
| AN-6 | Users reporting abuse | Automatic signals to mods |
| AN-7 | Google/Apple signing tokens correctly | Always verify tokens fully |
| AN-8 | Most users giving their real age | SD-003 residual risk, age check before launch |

## Legal context (research 22.12.2026, not legal advice)

- Austria: draft law banning social media under 14 (in review since 27.07.2026). Covers platforms with recommendation feeds of strangers' content, infinite scroll/autoplay, rewards for continuous use or re-engagement push. Messengers excluded. One-time age check at sign-up, method open (ID Austria possible). Matters if the BallUp feed gets such features.
- EU age verification app: ready for deployment according to the Commission (29.04.2026), target availability by end of 2026. Proves age without identity.
