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
| | [KR 1.2 #6](https://github.com/MockaSort-Studio/a2t-mrv/issues/6) Measurement entity fully modeled with provenance enforcement | ✅ Done |
| | [KR 1.3 #7](https://github.com/MockaSort-Studio/a2t-mrv/issues/7) Raw measurements are append-only at database level | ✅ Done |
| [OKR 2 — Developer Data Input #3](https://github.com/MockaSort-Studio/a2t-mrv/issues/3) | [KR 2.1 #8](https://github.com/MockaSort-Studio/a2t-mrv/issues/8) Developer completes project registration without staff intervention | ✅ Done |
| | [KR 2.2 #9](https://github.com/MockaSort-Studio/a2t-mrv/issues/9) Both ingestion modes operational with full provenance capture | ⬜ Open |
| | [KR 2.3 #10](https://github.com/MockaSort-Studio/a2t-mrv/issues/10) Developer submissions visible in admin view within seconds | ⬜ Open |
| [OKR 3 — Admin Visibility #4](https://github.com/MockaSort-Studio/a2t-mrv/issues/4) | [KR 3.1 #11](https://github.com/MockaSort-Studio/a2t-mrv/issues/11) Admin dashboard lists all projects with key metadata | ⬜ Open |
| | [KR 3.2 #12](https://github.com/MockaSort-Studio/a2t-mrv/issues/12) Admin can browse all measurement records with provenance via UI | ⬜ Open |
| | [KR 3.3 #13](https://github.com/MockaSort-Studio/a2t-mrv/issues/13) Every measurement traceable to its parent project | ⬜ Open |
| [OKR 6 — Production infrastructure #83](https://github.com/MockaSort-Studio/a2t-mrv/issues/83) | [KR 6.1 #84](https://github.com/MockaSort-Studio/a2t-mrv/issues/84) AWS compute/network/storage provisioned entirely from portable IaC | ✅ Done |
| | [KR 6.2 #85](https://github.com/MockaSort-Studio/a2t-mrv/issues/85) livedata runs on the VM via a devenv-built container, with self-hosted Postgres/PostGIS/TimescaleDB, reachable over HTTPS, auto-deployed on push | ✅ Done |
| [OKR 7 — Browser-level e2e coverage #125](https://github.com/MockaSort-Studio/a2t-mrv/issues/125) | [KR 7.1 #126](https://github.com/MockaSort-Studio/a2t-mrv/issues/126) A browser test harness drives the app from a clean devenv shell | ✅ Done |
| | [KR 7.2 #127](https://github.com/MockaSort-Studio/a2t-mrv/issues/127) The browser-only behaviours of the ingestion flow are pinned by specs | ⬜ Open |

### Appendices

**Dev Deployment**

Orthogonal to the MVP use cases above — infrastructure, not a saga use case. As anticipated below, it got its own KRs rather than folding into OKR 1–3: **[OKR 6 #83](https://github.com/MockaSort-Studio/a2t-mrv/issues/83)**, filed 2026-08-24.

Neither candidate path below was taken as originally scoped. What actually shipped first was a third, unplanned option — **Render (free tier) + Neon Postgres** (issue #71) — as a genuinely quick-and-dirty target to get *something* live with PR previews, not a production deploy. OKR 6 now formalizes the real production target: Path B's intent (self-hosted NixOS), generalized into actual Terraform/OpenTofu IaC and re-targeted at AWS EC2 instead of a hand-created Oracle Cloud VM. Render+Neon stays as-is for PR previews; OKR 6 covers production only.

RDS was evaluated and ruled out for the DB: standard AWS RDS for PostgreSQL does not support the `timescaledb` extension (restricts `shared_preload_libraries`) — the same constraint that ruled out Render's own Postgres in #71. Postgres/PostGIS/TimescaleDB self-host on the same EC2 instance as the app instead, data on a Terraform-provisioned EBS volume.

**Revision (2026-08-24):** KR 6.2 was originally specced as a full NixOS system (systemd units, `nixos-rebuild --target-host`, per Path B below). Redirected to `devenv container build` instead — devenv already produces standard OCI images directly from `devenv.nix`, runnable via plain Docker with no NixOS AMI/OS requirement on the target VM. Same "prod reflects dev" principle Path B was chosen for, without tying the deploy target to a NixOS-flavored image, which is a real portability constraint every other cloud/bare-metal option doesn't share (any VPS supports Docker; not all publish a NixOS AMI). A first NixOS-system PR was closed before landing in favor of this approach.

Two candidate paths considered at the time, kept below for history:

*Path A — Railway (starting point)*

- **Build & Trigger:** GH Actions on push to `main`, authenticated with a `RAILWAY_TOKEN` repo secret, runs `railway up` against the `a2t-mrv-web` service. Railway's own builder (Railpack) builds directly from `livedata/` source — no Dockerfile, no registry, no image we manage. Not Railway's native GitHub App auto-deploy — keeping the trigger inside GH Actions keeps one deploy path, consistent with the existing test/loc-gate gate. Docker/Dockerfile stays reserved solely for the Hall CI dispatch image (`a2t-mrv-env`) — nothing here defines or builds one.
- **Database:** separate Railway service `a2t-mrv-db`, sourced directly from the public `timescale/timescaledb-ha:pg15-all` image via Railway's "Docker Image" deploy source (pull and run, no build), with a persistent volume. Not Railway's managed Postgres plugin — vanilla, no PostGIS/TimescaleDB.
- **Networking:** the two services communicate over Railway's private network (`a2t-mrv-db.railway.internal`), never the public internet.
- **Secrets:** `DATABASE_URL`, `SECRET_KEY_BASE`, and the Basic Auth credential are Railway environment variables set per-service, distinct from the `RAILWAY_TOKEN` GitHub secret, which authorizes only the deploy trigger.
- **Domain:** placeholder subdomain on mockasort.com via Railway's custom-domain CNAME, pending the real name and DNS host.
- **Access control:** no application-level auth yet (deferred per Scope, above) — MVP gate is hardcoded HTTP Basic Auth via `Plug.BasicAuth`.
- **Pros:** fastest to stand up — managed TLS, dashboard, and volumes out of the box; one GH Actions workflow, no VM to operate.
- **Cons:** zero devenv/Nix involvement — Railpack decides the build environment, not `devenv.nix`; free tier is trial-credit, not indefinite; DB persistence is subject to Railway's own volume guarantees, not ours.

*Path B — Self-hosted NixOS (production-track)*

- **Host:** a NixOS VM on a genuinely free tier (e.g. Oracle Cloud "Always Free" Ampere A1 — real always-free compute, not trial credit).
- **Build & Deploy:** GH Actions runs `deploy-rs` (or `nixos-rebuild switch --flake .#a2t-mrv --target-host`) against the VM over SSH. The flake composes `devenv.nix`'s package set directly into the NixOS system config — the Elixir release runs as a native systemd unit. No Docker, no registry, anywhere in the path.
- **Database:** Postgres+PostGIS+TimescaleDB as a NixOS `services.postgresql` module, using the same extension configuration `devenv.nix` already defines for local dev — a real disk on the VM, not a PaaS-managed volume with its own limits.
- **Networking:** app and DB communicate over the VM's localhost/private interface — no external hop.
- **Domain:** placeholder subdomain, DNS A record → the VM's static IP; TLS via a Nix-managed ACME/Caddy service (`services.caddy` or equivalent).
- **Access control:** same hardcoded `Plug.BasicAuth` MVP gate as Path A.
- **Pros:** fully Nix-native — `devenv.nix` is literally what runs in prod, not a reinterpretation of it by a third-party builder; no Docker anywhere; no PaaS volume/DB constraints; the closest of the two to a genuine production deploy.
- **Cons:** we own VM ops — OS/security updates, no managed dashboard or TLS out of the box, all wired ourselves; more upfront setup than Path A; "free" means the VM host's always-free allowance, not a PaaS's guaranteed capacity.

**Browser-level test coverage**

Orthogonal to the MVP use cases — test infrastructure, not a use case — so it got its own KRs rather than folding into OKR 1–3, on the same reasoning as OKR 6: **[OKR 7 #125](https://github.com/MockaSort-Studio/a2t-mrv/issues/125)**, filed 2026-09-09.

The repo has no browser harness. What the suite tags `:integration` is `Phoenix.LiveViewTest` — server-side only, no browser, no JavaScript, no LiveView client. Reviewing #65 showed the gap is not academic, because the two levels *disagreed about the same defect*: an oversized upload crashed the LiveView under `Phoenix.LiveViewTest` (`consume_uploaded_entries/3` raising on a non-`done?` entry) but presented in Chrome as an inert button with no message, because LiveView's JS blocks submit while an entry carries an error. Only the browser shows what a user experiences; only LiveViewTest proved the server-side crash is reachable by a client without that guard. A second defect — the activity `<select>` being patched back to its default when a file was chosen after an activity — is a client-side DOM-patch behaviour no server-rendered assertion surfaces unprompted. Both shipped green against a 236-test suite.

Deliberately local-only at intake: **no CI job and no gating**. chromedriver still lands in `docker/` because [general.md](https://github.com/MockaSort-Studio/a2t-mrv/blob/main/docs/contributing/general.md) requires the docker folder to mirror the devenv environment — that rule is about parity, not about CI running the suite. Wallaby over Playwright: Elixir-native, one `mix test` runner, and it hooks the Ecto sandbox the repo already configures.

**Current Deployment**

Two live paths, both documented in the repository:

**Production** — Terraform-provisioned AWS EC2 instance running Docker Compose. Every push to `main` that touches `livedata/`, `devenv.nix`, or `deploy/` triggers `deploy-livedata.yml`, which builds the OCI image via `devenv container build`, pushes to GHCR, and SSH-deploys to the VM. Postgres, PostGIS, and TimescaleDB self-host on an EBS-backed volume alongside the app. See [`deploy/README.md`](https://github.com/MockaSort-Studio/a2t-mrv/blob/main/deploy/README.md) for the runbook and [`terraform/README.md`](https://github.com/MockaSort-Studio/a2t-mrv/blob/main/terraform/README.md) for the infrastructure module.

**PR preview** — Each pull request gets a short-lived Render deployment against its own Neon database branch, managed by `preview.yml`. Render + Neon is a convenience path for review only; it is not production. See [`docs/contributing/deployment.md`](https://github.com/MockaSort-Studio/a2t-mrv/blob/main/docs/contributing/deployment.md) for full details.

---

## Bug Fixes

- `devenv container build livedata` failed on Nix `MIX_ENV` attribute collision in `mixRelease` — [#108](https://github.com/MockaSort-Studio/a2t-mrv/issues/108)
- `test-livedata.yml` ran the full suite unconditionally on `merge_group` events instead of respecting the path-skip gate — [#119](https://github.com/MockaSort-Studio/a2t-mrv/issues/119)

### Appendix

**#65 — Bulk CSV upload (BulkImport + CsvParser):** CSV column contract is `measured_at, method, latitude, longitude, crs, values_json`. `crs` defaults to EPSG:4326 if blank. `values_json` must be a JSON object; if it contains commas it must be quoted using RFC 4180 doubling (`"{""key"":""value""}"`) — backslash escaping (`"\""`) is also accepted. All-or-nothing insert via `Ecto.Multi`; batch-internal duplicate check runs before the transaction. Against-existing dedup is caught via `Ecto.ConstraintError` rescue inside `Multi.run/3`. Broadcasts each inserted row on `"measurements:new"` via `Phoenix.PubSub` — the subscriber side is #66.

**#129 — Wallaby harness (KR 7.1):** `wallaby ~> 0.30` added as test-only dep with `runtime: false`; `httpoison ~> 2.0` override keeps hackney at 1.x — hackney 4.x uses `ct_expand` (removed in OTP 27). `Phoenix.Ecto.SQL.Sandbox` plug gated on `config :livedata, :sql_sandbox, true` (set only in `test.exs`). Chrome binary taken from `CHROME_BINARY` env var (`devenv.nix` exports it pointing at the pinned 153.0.8010.36 build); `base_url: "http://localhost:4002"` required — Wallaby does not derive it from `otp_app`. `runtime.exs` PORT override guarded with `config_env() != :test` so `server: true` binds 4002 and does not collide with a running `mix phx.server`. `test_helper.exs` gates `ensure_all_started(:wallaby)` on chromedriver responding successfully (not just existing on PATH). Smoke spec in `test/livedata_web/e2e/smoke_test.exs` inserts a project and asserts `#project-card-<id>` on the dashboard.

**#132 — Browser specs for the upload flow (KR 7.2):** Four `:e2e` Wallaby specs in `test/livedata_web/e2e/measurement_upload_e2e_test.exs` pin the client-side behaviours identified in review of #65: (1) `selected_activity_id` is preserved through `validate` re-renders triggered by `live_file_input` selection, so the activity picker is not cleared before submit; (2) per-entry upload errors `:too_large` and `:not_accepted` render their human-readable messages next to the file input; (3) clicking "Import file" immediately after attaching a file does not crash the LiveView — the browser's JS may shield the submit while the entry is still uploading, or the server handles it gracefully; (4) spine — visit activity show → follow "Upload file" link → import a valid CSV → assert `#upload-result` → navigate back → assert a stream row in `#measurements-table`. All four are tagged `:e2e` and excluded from `mix test` by default; they require chromedriver (provided by #128).

**#138 + #139 — TimescaleDB dropped; deployment path cost analysis (OKR 6):** #138 established that TimescaleDB is non-load-bearing: one `create_hypertable` call, zero analytics features used, five active workarounds imposed by chunk partitioning. Decision: drop TimescaleDB, move `raw_measurements` to plain Postgres with a B-tree index on `measured_at`. Self-referential FK and cross-table FK from `derived_measurement_sources` can now be restored. This lifts the self-hosted-DB constraint and makes AWS RDS/Aurora Postgres+PostGIS viable. #139 cost-compared three deployment paths against the current EC2 baseline (all estimates on-demand eu-west-1): **Path B (Hetzner CX22) ~$5/month** — 4× cheaper, identical ops posture, 4 GB RAM vs. 2 GB on t3.small; **Path A (AWS t4g.small, self-hosted DB) ~$17/month** — 15% cheaper than current, Graviton the only lever that moves cost on AWS at this scale; **Current (EC2 t3.small) ~$20/month**; **Path C (EC2 + RDS managed DB) ~$26–34/month** — managed-DB premium buys automated backups and patching but no cost win vs. self-managed at current scale; Multi-AZ doubles the DB cost again. No AWS managed service (CloudWatch, AWS Backup, ALB, Route 53) beats its self-managed equivalent on cost at this workload size. Recommendation: Path B. Full analysis in [`docs/deployment/README.md`](https://github.com/MockaSort-Studio/a2t-mrv/blob/main/docs/deployment/README.md).
