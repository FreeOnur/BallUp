# Sitzungen

Kurzes Gedächtnis zwischen den Sitzungen. Wird von jeder Sitzung **zuerst** gelesen, damit nicht der ganze Kontext neu geladen werden muss. Neueste oben, höchstens 5 Einträge (ältere löschen, Git hat die Historie). Je Eintrag höchstens 8 Zeilen.

Vorlage:

```
## TT.MM.JJJJ – <Thema in 3–6 Wörtern>
**Gemacht:** <PRs/Issues, kurz>
**Stand:** <wo wir stehen>
**Offen / wartet auf Onur:** <Frage-Issues>
**Als Nächstes:** <1–3 Punkte>
```

## 31.12.2026 – System design, threat model
**Gemacht:** threat model (STRIDE, attack tree, LINDDUN), 83 security requirements, decisions SD-001–SD-009 in `docs/system-design/`
**Stand:** Phases 4+5 done, final check passed. Notion Security updated.
**Offen / wartet auf Onur:** business model · pytm yes/no · age check before launch · legal review
**Als Nächstes:** refine backend/mobile security per module (sprint 1) · `docs/security/rules.md` admin line when admin module comes (SD-007)

## 13.11.2026 – Plan, workflow, English
**Gemacht:** master checklist, roadmap (9 sprints Phase 1), workflow, testing strategy, ADR 0022 `web/`, issue templates, labels → English, `sprint:1`/`sprint:2` set, issue titles translated, Notion updated
**Stand:** Sprint 1 starts 16.11. Everything new in English.
**Offen / wartet auf Onur:** merge planning PR · Mac for iOS (#217 collects iOS work until then)
**Als Nächstes:** Sprint 1: #216 #218 #219 #220 #160 · board: github.com/users/FreeOnur/projects/4 · then #173/#174 website + imprint

## 12.11.2026 – Agent-Team, erste Features

**Gemacht:** 121 Issues aus Notion (#76–#196) · Agent-Team mit 13 Rollen und 6 Skills (#197–#199) · Force-Update im Backend (#202, Teil von #160) · ADR 0021 (#212) · certifi-Sicherheitsupdate (#211) · Regeln „Nur das Nötigste“ (#210), Modellwahl nach Aufwand, dieses Sitzungs-Log
**Stand:** `main` grün. Doku auf `main` nur per `docs(team):`-PR (geschützt).
**Offen / wartet auf Onur:** #206 Zählt Doku zur 400-Zeilen-Grenze? · #201 Lücken im Profil
**Als Nächstes:** #160 M1 braucht zuerst das Ktor-Grundgerüst in `mobile/shared/core/network` · API-Image nach certifi-Update neu bauen und deployen (Onur) · nächste Story über `naechster-schritt`
