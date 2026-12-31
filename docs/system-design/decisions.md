# Decisions SD-001 – SD-009

Product and security decisions from the system design (Dec 2026). Decided by Onur; the reasoning quote is his, word for word (German). Repo/build decisions stay in `docs/adr/`.

## SD-001 Minimum age 14 with strict rules for under 18 (18.12.2026)

Options: A 14+ as in Notion · B 16+ at launch · **C 14+ with strict rules**.
For under 18: check-in visible to friends only, not findable by adults in search, DMs only between friends, adult friendships only after a real game.
Reasoning: „c ist valid sag ich“. Downside: more work; fake age remains (SD-003). Germany's consent age is 16 → parental consent for 14–15 there. Review: before launching in Germany.

## SD-002 Check-in visibility for adults (22.12.2026)

Strangers see only the number of people at a court, friends see names, ghost mode hides you completely. Onur's idea was Snap Map.
Reasoning: „passt schon“. Review: after the closed beta (is the map lively enough?).

## SD-003 Age verification (22.12.2026)

Options: **A self-declared + reports** · B EU age verification app / ID Austria · C provider (ID or face scan).
Decision: A first, then an ID check as the next step. Residual risk accepted.
Reasoning: „also zuerst mal nehme ich A und dann als nächstes irgendwie einen ausweisprüfer oder sowas“. Review: before public launch and when the Austrian under-14 law passes.

## SD-004 Retention of deleted messages and moderation (22.12.2026)

Deleted messages kept 90 days for moderation; reported content frozen until resolved. Mods see chats only on report, every access logged, users informed. Mods: volunteers, later paid; 18+, verified, 2FA, criminal record certificate for reports involving minors.
Reasoning: „ich sag 90 tage“ · mod rules: „einverstanden“. Review: during legal review.

## SD-005 Uploads and court verification (22.12.2026)

Courts reviewed (satellite, in-app photos/video, community, sources); unverified courts invisible to under 18; edits only after several reports + review, opening hours need photo proof; votes weighted by the existing trust score. Court photos: faces blurred. Profile photos free for everyone, porn/gore → ban. Limits: photo ≤ 10 MB, video ≤ 60 s / 100 MB, ≤ 20 uploads/day. Binding check on the server (quarantine → check → release).
Reasoning: trust score „muss ja nicht nur für Spiele verwendet werden“ · profile photos „kann man ja eig auf allen Plattformen“. Open: CSAM detection and reporting duties.

## SD-006 Email confirmation by code (24.12.2026)

Replaces Notion "no email confirmation". Code by email, same answers whether or not an email exists. 2FA stays optional for users, mandatory for mods/admins.
Reasoning: „100% machen wir das dass code gesendet wird nicht das jemand unendlich viele accounts erstellen kann“.

## SD-007 Admin access (24.12.2026)

Zero trust via Tailscale: admin functions not on the public API, Tailscale ACLs (only Onur's and Maurice's laptops), Tailnet Lock, hardware keys as 2FA, separate admin account, ntfy alert on every admin login, admin actions audited, quarantine runbook. Onur's idea: admin only from own device, instant quarantine.
Reasoning: „ok“. Review: when more than two people need admin access (then e.g. Teleport).

## SD-008 Friendship between adults and under 18 (27.12.2026, changed 31.12.2026)

The attack tree showed three paths running through this friendship. First chose B (no DMs), then changed to **D**: DMs between friends allowed with safeguards – no photos/files, notice "You are chatting with an adult", filter for handles/numbers, one-tap report, reported adults cannot message under 18 until resolved. Adults still don't see a friend's check-in under 18. Residual risk accepted.
Reasoning: „an sich kann man auch mit 14 jährigen schreiben auf insta so ohne problem halt verantwortung also würde ich das glaube doch erlauben zu schreiben aber muss man halt bissle mehr aufpassen“. Review: after the beta and after the first moderation case with a minor.

## SD-009 Second server with a database replica (31.12.2026)

Onur found the single point of failure himself. Options: A one server + backups · **B second small server elsewhere with streaming replica, manual failover** · C full high availability.
Second CX23 (€5.49/month excl. VAT and IPv4, Hetzner price since 15.06.2026) in Nuremberg or Helsinki, replication over Tailscale/private network, nightly `pg_dump` stays. RPO minutes instead of 24 h.
Reasoning: „B ist gut ja hä das warum hast du ja selber schon gesagt“. Review: from ~10,000 daily users (then C).
