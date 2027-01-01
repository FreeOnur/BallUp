# Data flow and trust boundaries

As of 31.12.2026. Drawn from existing decisions (Notion, ADRs), checked by Onur.

## Where things run

| Part | Where | Reachable from outside? |
|---|---|---|
| Android/iOS app | Users' phones | – (never trusted) |
| Caddy (TLS, reverse proxy) | Hetzner CX23 Falkenstein, Docker | Yes: 80/443 for `ballup.eu`, `api.ballup.eu`, `status.ballup.eu` |
| FastAPI (REST, WebSocket, SSE) | same server | only via Caddy |
| PostgreSQL + PostGIS | same server | No, internal Docker network |
| Redis (cache, live data, jobs) + worker | same server | No |
| DB replica (SD-009) | second CX23, other location | No, only over Tailscale/private network |
| Monitoring (Grafana, Prometheus, Tempo, Uptime Kuma) | same server | Status page only; admin via SSH tunnel |
| Media | Hetzner Object Storage | Via links (quarantine first, SD-005) |
| Backups | nightly `pg_dump` + Hetzner backups | No |
| Admin access | SSH and admin functions only via Tailscale (SD-007) | No (port 22 closed) |
| Deployment | script from own laptop → Docker Hub (private) → server (ADR 0018) | – |
| Third parties | Google/Apple sign-in, Mapbox, Resend, Mistral, APNs/FCM, Play Integrity/App Attest | – |

## Diagram

Each box is a trust boundary: data moves from less to more trusted there, and that is where checks happen.

```mermaid
flowchart LR
  subgraph TB1["Boundary 1: phone (untrusted)"]
    APP["BallUp app<br/>Kotlin/Swift + KMP<br/>local DB encrypted<br/>tokens in Keystore/Keychain"]
  end
  subgraph TB2["Boundary 2: internet / third parties"]
    GA["Google / Apple sign-in"]
    MB["Mapbox"]
    PUSH["APNs / FCM"]
    INT["Play Integrity / App Attest"]
    MIS["Mistral"]
    RES["Resend"]
  end
  subgraph TB3["Boundary 3: Hetzner server (Docker)"]
    CADDY["Caddy TLS 443"]
    API["FastAPI"]
    WRK["Worker"]
    subgraph TB4["Boundary 4: internal network"]
      PG[("PostgreSQL + PostGIS")]
      RD[("Redis")]
    end
    MON["Monitoring"]
  end
  REP[("DB replica<br/>2nd server")]
  subgraph TB5["Boundary 5: Object Storage"]
    OBJ[("Photos / videos")]
  end
  subgraph TB6["Boundary 6: admins (Onur, Maurice)"]
    ADM["Laptop + Tailscale"]
    HUB["Docker Hub (private)"]
  end
  APP -- "HTTPS" --> CADDY --> API
  API --> PG
  API --> RD --> WRK --> PG
  PG -- "replication" --> REP
  APP -- "get ID token" --> GA
  API -- "verify token" --> GA
  APP -- "map tiles" --> MB
  APP -- "get verdict" --> INT
  API -- "verify verdict" --> INT
  API -- "signed upload URL" --> OBJ
  APP -- "upload to quarantine" --> OBJ
  WRK -- "check + release" --> OBJ
  WRK -- "push" --> PUSH --> APP
  API -- "prompt" --> MIS
  WRK -- "mail" --> RES
  ADM -- "SSH / admin via Tailscale" --> TB3
  ADM -- "push image" --> HUB -- "pull image" --> TB3
  API --> MON
```

## Open points

- Media links for minors' photos: time-limited signed URLs (SEC-UP-06)
- Single server is a single point of failure → SD-009 (replica, manual failover)
