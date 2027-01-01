# System design & threat model

Worked out by Onur with Claude, 18–31 Dec 2026, following the `projekt-systemdesign` process (Onur designs and decides, Claude asks, checks and writes). Product and stack basics stay in Notion (Technical Planning) and `docs/adr/`.

**Risk level: L** – location data, chat, minors (14+), payments.

| File | Content |
|---|---|
| [data-flow.md](data-flow.md) | Where everything runs, data flow diagram, trust boundaries |
| [threat-model.md](threat-model.md) | Assets, attack surface, STRIDE per entry point, attack tree, LINDDUN, assumptions |
| [security-requirements.md](security-requirements.md) | 83 requirements with ID, source and test, permission matrix |
| [decisions.md](decisions.md) | SD-001 – SD-009 (product/security decisions, Onur's reasoning) |

## Status

| Phase | Status |
|---|---|
| 1 Requirements | Done (Notion: Non-Functional-Requirements) |
| 2 Sizing | Gap: no requests/s, storage/year yet |
| 3 Architecture | Done (Notion, ADRs, ER diagram) |
| 4 Threat model | Done 31.12.2026, gate passed: every risk ≥ 15 has a measure or is accepted |
| 5 Security requirements | Done 31.12.2026, final check passed |

## Accepted residual risks

| Risk | Decision | Review |
|---|---|---|
| Fake age (adult claims to be a teen), risk 15 | SD-003: self-declared age for now | Before public launch, or when the Austrian under-14 law passes |
| Game → friendship → DM between adult and teen | SD-008 option D: DMs allowed with safeguards | After closed beta / first moderation case with a minor |

## Open

- Business model (subscription vs. e.g. tournament fees) → payment security after that
- Threat model as code with OWASP pytm: yes/no
- Legal review: DPIA, processor agreements, CSAM detection and reporting duties, Austrian under-14 law (no legal advice given here)
- `docs/security/rules.md` still says `/admin/v1` with admin role; SD-007 moves admin functions off the public API (Tailscale only) – update when the admin module is built
- Per module: refine backend and mobile security before each module (sprint 1: auth, map, courts, media)
