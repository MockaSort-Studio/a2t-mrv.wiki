_Saga type: product MVP. Repo: a2t-mrv. Status: active. Filed: 2026-07-20._

---

## Design Doc

### Problem Statement

Carbon farming project operators face a fragmented and largely manual MRV process at the moment EU regulatory expectations are sharpening. The CRCF imposes strict requirements on methodology versioning, baseline pinning, per-gas quantification, geographic and imagery metadata, cross-scheme deduplication, and a full audit trail on every state change — requirements that spreadsheets and ad-hoc scripts were not designed to meet.

Operators must collect monitoring data from heterogeneous sources (soil samples, satellite imagery, field surveys, model outputs) and assemble auditable packages for certification bodies, yet no standard digital infrastructure connects data ingestion to methodology-defined quantification or gives certification bodies a controlled, traceable window into evidence without manual handoffs. The result is long audit cycles, opaque provenance chains, and per-project compliance overhead that constrains who can participate in carbon markets.

### Scope

**MVP use cases targeted**

| ID | Use Case |
|---|---|
| UC-1 | **Project commissioning** — developer UI to register a new project: geo-location, activity type, land boundaries, connected methodology |
| UC-2 | **Raw measurement data collection** — developer UI for intuitive ingestion of raw measurements to be used for CRU computation |
| UC-3 | **Project auditing** — admin UI to inspect project and developer information, CRU integrity, and collected data |

**In scope**
- Entity hierarchy: `projects → activities → measurements` — Postgres + PostGIS + TimescaleDB
- Raw measurement hypertable with append-only semantics, supersession model, content-hash deduplication (CRCF-25, -26, -28)
- Derived measurements and their source junction table (CRCF-23, -24, -33)
- Developer-facing project registration flow (UC-1)
- Measurement ingestion (UC-2)
- Admin visibility dashboard (UC-3)

**Out of scope for MVP**
- Formula engine and CRU computation
- Authentication and RBAC (AUTH requirements deferred — `9 mag 2026` design doc note)
- Cross-scheme deduplication API (CRCF-05)
- Baseline registry and versioning (CRCF-03, -10)
- Certificate generation (CRCF-11)
- Cold-storage tiering (CRCF-31, -32)

### System Design

**Stack:** Elixir / Phoenix + Ecto, PostgreSQL 15 with PostGIS 3 and TimescaleDB 2, devenv (Nix) for local environment, Hall dispatch Docker image for CI execution.

**Entity hierarchy**

```mermaid
erDiagram
    projects ||--o{ project_parcels : "LPIS snapshot (CRCF-36)"
    projects ||--o{ activities : "many per project (CRCF-34)"
    activities ||--o{ activity_methodologies : "many methodologies (CRCF-35)"
    activities ||--o{ raw_measurements : "append-only hypertable (CRCF-21)"
    activities ||--o{ derived_measurements : "computed outputs (CRCF-23)"
    raw_measurements ||--o{ derived_measurement_sources : "single-consumption FK (CRCF-33)"
    derived_measurements ||--o{ derived_measurement_sources : "source traceability (CRCF-24)"
```

**Key design decisions**
- **Spatial boundary as `geometry(MultiPolygon, 4326)`** — supports fragmented forest plots; SRID embedded in geometry satisfies CRCF-37 without a separate column
- **Raw measurements as append-only hypertable** — corrections insert a new record and mark the original `is_superseded = true` with `superseded_by` FK; original retained for audit (CRCF-25, -26)
- **`content_hash` uniqueness** — SHA-256 of `(activity_id, measured_at, provenance, values)` enforced at DB level; duplicate submission rejected without application-layer check (CRCF-28)
- **`provenance` and `values` as JSONB** — payload schema varies per `source_type` and methodology version; correctness enforced by config-driven JSON Schema validation at the application gate, not in the DB schema (CRCF-04, -07, -27)
- **TimescaleDB over plain Postgres** — Ecto-native, DB-level deduplication on partitioned tables, native chunk tiering for future cold storage; ~300K rows/s write throughput vs ~50–100K for plain Postgres

### Verification Criteria

| # | Criterion | KR |
|---|---|---|
| VC1 | All migrations run clean on a fresh DB with PostGIS + TimescaleDB; schema matches design doc appendix C | KR 1.1, 1.2 |
| VC2 | Raw measurement insert with duplicate `content_hash` is rejected at DB level | KR 1.2 |
| VC3 | `is_superseded = true` with `superseded_by = nil` is rejected; self-reference `superseded_by = id` is rejected | KR 1.2, 1.3 |
| VC4 | Raw measurement records cannot be updated or deleted after insert | KR 1.3 |
| VC5 | Developer can register a project with valid spatial boundary via UI; invalid geometry is rejected with field-level error (CRCF-38) | KR 2.1 |
| VC6 | Developer can submit a raw measurement via UI (manual entry and file upload modes); partial import is rejected in full (CRCF-27) | KR 2.2 |
| VC7 | Developer submission is reflected in admin view without manual refresh | KR 2.3 |
| VC8 | Admin dashboard lists all projects with name, status, activity count, and spatial boundary reference | KR 3.1 |
| VC9 | Admin can browse raw measurement records with provenance metadata | KR 3.2 |
| VC10 | Every measurement traceable to its parent activity and project via FK chain | KR 3.3 |

### Plan

| OKR | KR | Status |
|---|---|---|
| [OKR 1 — Data Foundation #2](https://github.com/MockaSort-Studio/a2t-mrv/issues/2) | [KR 1.1 #5](https://github.com/MockaSort-Studio/a2t-mrv/issues/5) Project entity fully modeled at schema level | ✅ Done |
| | [KR 1.2 #6](https://github.com/MockaSort-Studio/a2t-mrv/issues/6) Measurement entity fully modeled with provenance enforcement | 🔄 In Progress |
| | [KR 1.3 #7](https://github.com/MockaSort-Studio/a2t-mrv/issues/7) Raw measurements are append-only at database level | ✅ Done |
| [OKR 2 — Developer Data Input #3](https://github.com/MockaSort-Studio/a2t-mrv/issues/3) | [KR 2.1 #8](https://github.com/MockaSort-Studio/a2t-mrv/issues/8) Developer completes project registration without staff intervention | 🔄 Review |
| | [KR 2.2 #9](https://github.com/MockaSort-Studio/a2t-mrv/issues/9) Both ingestion modes operational with full provenance capture | ⬜ Open |
| | [KR 2.3 #10](https://github.com/MockaSort-Studio/a2t-mrv/issues/10) Developer submissions visible in admin view within seconds | ⬜ Open |
| [OKR 3 — Admin Visibility #4](https://github.com/MockaSort-Studio/a2t-mrv/issues/4) | [KR 3.1 #11](https://github.com/MockaSort-Studio/a2t-mrv/issues/11) Admin dashboard lists all projects with key metadata | ⬜ Open |
| | [KR 3.2 #12](https://github.com/MockaSort-Studio/a2t-mrv/issues/12) Admin can browse all measurement records with provenance via UI | ⬜ Open |
| | [KR 3.3 #13](https://github.com/MockaSort-Studio/a2t-mrv/issues/13) Every measurement traceable to its parent project | ⬜ Open |

---

## Appendix: Dev Deployment (Railway)

Orthogonal to the MVP use cases above — hosting infrastructure, not a saga use case. No OKR/KR maps to this; if it later needs specialist dispatch, it gets its own KR rather than folding into OKR 1–3.

**Platform:** Railway (railway.com), free tier.

**Image build:** `devenv container` (nix2container) builds a runtime image from the same Nix closure as local dev — distinct from `.hall-contract.yaml`'s `a2t-mrv-env`, which stays CI-only and is never deployed. Adding the `containers.<name>` block to `devenv.nix` is implementation work, not yet done.

**Pipeline:**

```mermaid
flowchart LR
    A[Push to main] --> B[GitHub Actions]
    B --> C["devenv container build (nix2container)"]
    C --> D[Push image to GHCR]
    D --> E[Trigger Railway redeploy]
    E --> F["Railway: a2t-mrv-web"]
    F --> G["Railway: a2t-mrv-db\nTimescaleDB + PostGIS, persistent volume"]
    F --> H["<placeholder-subdomain>.mockasort.com\nvia Railway custom domain"]
```

**Services:**
- `a2t-mrv-web` — Railway "Docker Image" source, deployed from the GHCR tag GitHub Actions just pushed. Railway does not build this from source (no Nixpacks auto-detect) — GH Actions remains the build authority.
- `a2t-mrv-db` — **not** Railway's managed Postgres plugin (vanilla Postgres, no PostGIS/TimescaleDB). A Timescale+PostGIS-capable image (e.g. `timescale/timescaledb-ha:pg15-all`) deployed as its own Docker Image service, with a Railway volume for persistence.

**Deploy trigger:** on merge to `main` — dev environment always reflects latest merged work.

**Domain:** custom subdomain on mockasort.com via Railway's custom-domain CNAME. Using `<placeholder-subdomain>.mockasort.com` until the real name and DNS host are confirmed — correct before first real deploy.

**Access control:** no application-level auth exists yet (AUTH deferred per Scope, above). MVP gate is hardcoded HTTP Basic Auth via `Plug.BasicAuth` in the Phoenix endpoint, credential from an env var — not a real user/auth system, just a door.

**Watch-item:** Railway's free tier is trial-credit based, not unconditionally-free always-on hosting. Confirm it covers two continuously-running services (app + stateful DB) before treating this as the durable dev environment rather than a stopgap.

---

## Bug Fixes

_(None yet — saga is active)_
