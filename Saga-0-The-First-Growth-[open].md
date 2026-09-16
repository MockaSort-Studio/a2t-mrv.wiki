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
| [OKR 4 — Authentication & Access Control #61](https://github.com/MockaSort-Studio/a2t-mrv/issues/61) | [KR 4.1 #179](https://github.com/MockaSort-Studio/a2t-mrv/issues/179) Admin flag in authenticated session; admin routes gated | ⬜ Open |
| [OKR 6 — Production infrastructure #83](https://github.com/MockaSort-Studio/a2t-mrv/issues/83) | [KR 6.1 #84](https://github.com/MockaSort-Studio/a2t-mrv/issues/84) AWS compute/network/storage provisioned entirely from portable IaC | ✅ Done |
| | [KR 6.2 #85](https://github.com/MockaSort-Studio/a2t-mrv/issues/85) livedata runs on the VM via a devenv-built container, with self-hosted Postgres/PostGIS/TimescaleDB, reachable over HTTPS, auto-deployed on push | ✅ Done |
| [OKR 7 — Browser-level e2e coverage #125](https://github.com/MockaSort-Studio/a2t-mrv/issues/125) | [KR 7.1 #126](https://github.com/MockaSort-Studio/a2t-mrv/issues/126) A browser test harness drives the app from a clean devenv shell | ✅ Done |
| | [KR 7.2 #127](https://github.com/MockaSort-Studio/a2t-mrv/issues/127) The browser-only behaviours of the ingestion flow are pinned by specs | ✅ Done |
| [OKR 8 — AWS-native production deployment #146](https://github.com/MockaSort-Studio/a2t-mrv/issues/146) | [KR 8.1 #147](https://github.com/MockaSort-Studio/a2t-mrv/issues/147) Terraform provisions the full AWS-native resource layer | ⬜ Open |
| | [KR 8.2 #148](https://github.com/MockaSort-Studio/a2t-mrv/issues/148) CloudFormation-provisioned CodeDeploy pipeline replaces the SSH deploy step | ⬜ Open |
| | [KR 8.3 #149](https://github.com/MockaSort-Studio/a2t-mrv/issues/149) App runs against RDS and authenticates through Cognito | ⬜ Open |

### Appendices

**Deployment**

Orthogonal to the MVP use cases above — infrastructure, not a saga use case. Got its own KRs: **[OKR 6 #83](https://github.com/MockaSort-Studio/a2t-mrv/issues/83)**, filed 2026-08-24.

Two candidate deployment paths were considered at intake:

*Railway (starting point):* GH Actions triggers `railway up` against the `a2t-mrv-web` service; Railway's Railpack builder runs directly from `livedata/` source. DB as a separate Railway service sourcing `timescale/timescaledb-ha:pg15-all`. Fastest to stand up — managed TLS, dashboard, volumes out of the box — but Railpack owns the build environment rather than `devenv.nix`, and free tier is trial credit, not indefinite.

*Self-hosted NixOS (production-track):* A NixOS VM (e.g. Oracle Cloud Always Free Ampere A1) with `deploy-rs` deploying a flake that composes `devenv.nix` directly into the system config. Elixir release as a native systemd unit, Postgres+PostGIS+TimescaleDB as a `services.postgresql` module — the same configuration `devenv.nix` defines for local dev. Fully Nix-native, no Docker anywhere; the closest to genuine production at the cost of full VM ops responsibility.

Neither path was taken as originally scoped. What actually shipped first was a third option — **Render (free tier) + Neon Postgres** (issue #71) — as a quick-and-dirty target to get something live with PR previews. OKR 6 then formalized the real production target: the NixOS intent generalized into Terraform IaC and re-targeted at AWS EC2. Render+Neon remains for PR previews; OKR 6 covers production only.

Within OKR 6, KR 6.2 was redirected from full NixOS (systemd units, `nixos-rebuild --target-host`) to `devenv container build` — devenv produces standard OCI images directly from `devenv.nix`, runnable via plain Docker with no NixOS AMI requirement. Same "prod reflects dev" principle, without tying the target to a NixOS-flavored image that most VPS providers don't publish. A first NixOS-system PR was closed before landing in favor of this approach.

RDS was ruled out during OKR 6 scoping: standard AWS RDS does not support the `timescaledb` extension (restricts `shared_preload_libraries`). Postgres/PostGIS/TimescaleDB self-hosted on EC2, data on a Terraform-provisioned EBS volume — until #138 dropped TimescaleDB entirely (see Appendix entry below), which lifted the managed-DB constraint.

**What's live:**

**Production** — Terraform-provisioned AWS EC2 instance running Docker Compose. Every push to `main` touching `livedata/`, `devenv.nix`, or `deploy/` triggers `deploy-livedata.yml`, which builds the OCI image via `devenv container build`, pushes to GHCR, and SSH-deploys to the VM. Postgres and PostGIS self-host on an EBS-backed volume alongside the app. See [`deploy/README.md`](https://github.com/MockaSort-Studio/a2t-mrv/blob/main/deploy/README.md) and [`terraform/README.md`](https://github.com/MockaSort-Studio/a2t-mrv/blob/main/terraform/README.md).

**PR preview** — Each PR gets a short-lived Render deployment against its own Neon database branch, managed by `preview.yml`. Not production. See [`docs/contributing/deployment.md`](https://github.com/MockaSort-Studio/a2t-mrv/blob/main/docs/contributing/deployment.md).

**AWS-native deployment decision (#139):**

TimescaleDB dropped in #138 makes AWS RDS and Aurora Postgres+PostGIS viable. #139 compared self-hosted (Hetzner) against AWS-native paths on cost, at two scales, all on-demand eu-west-1:

| Path | MVP — single app, no SLA | Enterprise — multi-service, RBAC, SLA |
|---|---|---|
| Current — AWS EC2 t3.small | ~$20/month | — |
| Path B — Hetzner | ~$5/month (CX22) | ~$20–25/month (CX32 + Authentik + Object Storage) |
| **AWS-native (RDS, no Aurora)** | **~$45/month (EC2 + RDS)** | ~$47–137/month (EC2 + Aurora Serverless v2 at scale + full managed stack) |

Hetzner wins on raw cost at both scales — that comparison stands as reference data. It is not the basis for the deployment decision. The platform runs on AWS-native infrastructure for three reasons, independent of cost:

- **Security posture.** IAM-scoped access, Secrets Manager/Parameter Store for credentials instead of env files on a VM, AWS Shield Standard for DDoS coverage, managed encryption-at-rest by default on RDS/EBS.
- **Infra maintenance effort.** RDS handles OS/DB patching, automated backups, and point-in-time recovery — removing DIY cron+rsync backup scripting and manual `apt` patching from the operational surface entirely, not just reducing it.
- **Scalability.** RDS storage autoscaling and instance-class upgrades happen without a re-platform. BEAM's concurrency model pairs naturally with AWS's elasticity primitives (ASG, target tracking) if the app needs to scale horizontally.

**Database: RDS now, not Aurora.** Aurora Serverless v2's HA/auto-scaling premium is real but unjustified before RDS is actually under load — provisioning it today pays for headroom nothing is using. Start on RDS PostgreSQL/PostGIS (single-AZ, `db.t4g.small`, ~$28/month). Migrate to Aurora Serverless v2 as a deliberate next step, triggered by measured RDS saturation — sustained high CPU/connections, storage autoscaling firing repeatedly, or a documented uptime SLA requiring Multi-AZ-equivalent HA — not by a calendar date or a qualitative checklist. Postgres → Aurora is a one-time data export + import with no schema changes when that trigger is hit.

**Compute: EC2, not Fargate/EKS.** LiveView holds view state in a long-lived server-side process per connected client — the entire mechanism depends on that process surviving. ECS Fargate reschedules/evicts tasks as routine behavior, not an edge case; every LiveView session on a rescheduled task drops, and Elixir/BEAM's 10–30s cold start (VM boot + OTP supervision tree + Phoenix endpoint startup) compounds it. EKS has the same ephemeral-pod problem — worse without anti-affinity/PodDisruptionBudget tuning — plus a ~$73/month control plane before a single worker node runs, wildly disproportionate to a one-or-two-service Elixir app. EC2 gives BEAM/OTP the stable, long-lived compute it's designed around; horizontal scaling, if needed later, comes from an ASG plus `libcluster`'s AWS clustering strategy, which preserves process persistence instead of fighting it.

**AWS-native target architecture (current scope):**

| Component | Monthly est. |
|---|---|
| EC2 t4g.small (livedata) | ~$13–17 |
| RDS PostgreSQL `db.t4g.small` (PostGIS, Single-AZ) | ~$28–34 |
| AWS Cognito (< 50K MAU free; SAML for cert bodies) | $0–20 |
| S3 Standard-IA + Glacier lifecycle (warm/cold tier, CRCF retention compliance) | ~$1–10 |
| AWS Secrets Manager | ~$2–5 |
| **Total** | **~$44–86** |

A second EC2 instance for the methodology engine (OKR 5) gets added when that service ships — it isn't part of today's deployment scope. CloudWatch/CloudTrail get added when log/metrics volume actually justifies the cost over the current logrotate-based approach — a usage trigger, not a cost-convenience exclusion. Cognito covers RBAC and certification-body SAML federation. S3 lifecycle automates CRCF-compliant hot/warm/cold tiering without custom code.

**Browser-level test coverage**

Orthogonal to the MVP use cases — test infrastructure, not a use case — so it got its own KRs rather than folding into OKR 1–3, on the same reasoning as OKR 6: **[OKR 7 #125](https://github.com/MockaSort-Studio/a2t-mrv/issues/125)**, filed 2026-09-09.

The repo has no browser harness. What the suite tags `:integration` is `Phoenix.LiveViewTest` — server-side only, no browser, no JavaScript, no LiveView client. Reviewing #65 showed the gap is not academic, because the two levels *disagreed about the same defect*: an oversized upload crashed the LiveView under `Phoenix.LiveViewTest` (`consume_uploaded_entries/3` raising on a non-`done?` entry) but presented in Chrome as an inert button with no message, because LiveView's JS blocks submit while an entry carries an error. Only the browser shows what a user experiences; only LiveViewTest proved the server-side crash is reachable by a client without that guard. A second defect — the activity `<select>` being patched back to its default when a file was chosen after an activity — is a client-side DOM-patch behaviour no server-rendered assertion surfaces unprompted. Both shipped green against a 236-test suite.

Deliberately local-only at intake: **no CI job and no gating**. chromedriver still lands in `docker/` because [general.md](https://github.com/MockaSort-Studio/a2t-mrv/blob/main/docs/contributing/general.md) requires the docker folder to mirror the devenv environment — that rule is about parity, not about CI running the suite. Wallaby over Playwright: Elixir-native, one `mix test` runner, and it hooks the Ecto sandbox the repo already configures.

---

## Bug Fixes

- `devenv container build livedata` failed on Nix `MIX_ENV` attribute collision in `mixRelease` — [#108](https://github.com/MockaSort-Studio/a2t-mrv/issues/108)
- `test-livedata.yml` ran the full suite unconditionally on `merge_group` events instead of respecting the path-skip gate — [#119](https://github.com/MockaSort-Studio/a2t-mrv/issues/119)

### Appendix

**#65 — Bulk CSV upload (BulkImport + CsvParser):** CSV column contract is `measured_at, method, latitude, longitude, crs, values_json`. `crs` defaults to EPSG:4326 if blank. `values_json` must be a JSON object; if it contains commas it must be quoted using RFC 4180 doubling (`"{""key"":""value""}"`) — backslash escaping (`"\""`) is also accepted. All-or-nothing insert via `Ecto.Multi`; batch-internal duplicate check runs before the transaction. Against-existing dedup is caught via `Ecto.ConstraintError` rescue inside `Multi.run/3`. Broadcasts each inserted row on `"measurements:new"` via `Phoenix.PubSub` — the subscriber side is #66.

**#129 — Wallaby harness (KR 7.1):** `wallaby ~> 0.30` added as test-only dep with `runtime: false`; `httpoison ~> 2.0` override keeps hackney at 1.x — hackney 4.x uses `ct_expand` (removed in OTP 27). `Phoenix.Ecto.SQL.Sandbox` plug gated on `config :livedata, :sql_sandbox, true` (set only in `test.exs`). Chrome binary taken from `CHROME_BINARY` env var (`devenv.nix` exports it pointing at the pinned 153.0.8010.36 build); `base_url: "http://localhost:4002"` required — Wallaby does not derive it from `otp_app`. `runtime.exs` PORT override guarded with `config_env() != :test` so `server: true` binds 4002 and does not collide with a running `mix phx.server`. `test_helper.exs` gates `ensure_all_started(:wallaby)` on chromedriver responding successfully (not just existing on PATH). Smoke spec in `test/livedata_web/e2e/smoke_test.exs` inserts a project and asserts `#project-card-<id>` on the dashboard.

**#132 — Browser specs for the upload flow (KR 7.2):** Five `:e2e` Wallaby features in `test/livedata_web/e2e/measurement_upload_e2e_test.exs` pin the client-side behaviours identified in review of #65. Spec 2 from the issue is split into 2a and 2b for isolation: (1) `selected_activity_id` is preserved through `validate` re-renders — `find(css("#activity-select"), fn el -> click(el, option(label)) end)` selects the option (Wallaby 0.31.0 has no `select/3`; option selection uses `find/3` callback + `Query.option/1`); (2a) an oversized file (>5 MB) renders "File too large" at `p.text-error`; (2b) a non-CSV file renders "Only CSV files are accepted" at `p.text-error`; (3) clicking "Import file" immediately after attaching does not crash the LiveView — browser JS may shield the submit while the entry is in-flight, spec guards either way; (4) spine — visit activity show → click `#activity-upload-link` → attach CSV → import → assert `#upload-result` → visit activity show → assert `#measurements-count` contains "Showing 1". All five are tagged `:e2e` and excluded from `mix test` by default; they require chromedriver (provided by #128).

**#142 — TimescaleDB drop implemented (supersedes KR 6.2 self-hosted-DB constraint):** Migration `20260912000001` delivers the decision from #138. `raw_measurements` is now a plain Postgres table: simple primary key on `id` (not composite), unique index on `content_hash` alone (not `[content_hash, measured_at]`), BRIN index on `measured_at` for time-range and staleness-monitoring queries. The self-referential FK on `superseded_by` (@req: CRCF-26) and the cross-table FK from `derived_measurement_sources.source_id` (@req: CRCF-33) are now DB-enforced. `unique_constraint(:content_hash)` works correctly — duplicates return `{:error, changeset}` instead of raising `Ecto.ConstraintError` (@req: CRCF-28). `foreign_key_constraint(:activity_id)` uses exact-name match — `match: :suffix` workaround removed (@req: CRCF-21). All measurement test suites switched to `async: true`. The self-hosted-DB constraint recorded at KR 6.2 is superseded: AWS RDS/Aurora Postgres+PostGIS is now fully viable.

**#150 — RDS PostgreSQL/PostGIS + Secrets Manager credential rotation (KR 8.1, Item):** `terraform/modules/rds/` provisions `db.t4g.small` Single-AZ RDS PostgreSQL 15 with a custom parameter group (`postgres15` family; `rds.allowed_extensions` whitelists the PostGIS 3.x family). Master password managed by RDS via `manage_master_user_password = true` — Secrets Manager secret created and rotated automatically; ARN surfaced as `terraform output db_secret_arn`. Deletion protection on; 7-day automated backups; gp3 storage with autoscaling to 100 GiB. Performance Insights enabled (7-day free retention) — this is the measurement instrument for the Aurora-migration trigger documented above ("sustained high CPU/connections, storage autoscaling firing repeatedly, or a documented uptime SLA"). Enhanced Monitoring at 60s interval (IAM role `a2t-mrv-rds-monitoring`). CloudWatch log exports: `postgresql` and `upgrade`. Separate `a2t-mrv/secret-key-base` Secrets Manager secret provisioned as a placeholder for the Phoenix app. `modules/infra` extended with two private subnets in different AZs for the DB subnet group; exposes `vpc_id`, `db_subnet_ids`, `app_security_group_id` outputs consumed by `modules/rds`. PR #154.

**#151 — S3 bucket with CRCF-compliant lifecycle tiering (KR 8.1, PR #155):** New `terraform/modules/storage` module. Encryption: SSE-S3 (AES-256) — no per-request KMS cost, meets encryption-at-rest requirement; switch to SSE-KMS if a regulatory audit later requires explicit key management trails. Versioning enabled. Lifecycle rule `crcf-retention-tiering` (@req CRCF-31, CRCF-32): Standard → Standard-IA at 30 days (warm), Standard-IA → Glacier at 90 days (cold); same schedule for noncurrent object versions. Full public access block always applied. Bucket policy (HTTPS-only + EC2 role allow) is conditional on `ec2_instance_role_arn` — set empty now, wired from the infra module IAM role output when issue-153 provisions the instance profile. Bucket ARN exported as `storage_bucket_arn` for issue-153 to scope IAM policy to the exact resource.

**#153 — EC2 instance profile and CodeDeploy agent prep (KR 8.1, Item):** New `terraform/modules/infra/iam.tf`. IAM role `a2t-mrv-ec2` (EC2 service principal) with inline policy: `secretsmanager:GetSecretValue` scoped to three exact secret ARNs (RDS credential from #150, SECRET_KEY_BASE from #150, Cognito client from the cognito module); `s3:ListBucket` on the exact bucket ARN; `s3:GetObject/PutObject/DeleteObject` on bucket objects. No wildcards in any resource ARN. Circular dependency between infra (needs S3 ARN for IAM) and storage (needs role ARN for bucket policy) broken by constructing `arn:aws:s3:::${var.storage_bucket_name}` from the bucket name string — S3 ARNs carry no region or account component. Root `ec2_instance_role_arn` variable removed; storage module now receives `module.infra.instance_role_arn` directly. `modules/infra` gains four new required variables: `db_secret_arn`, `secret_key_base_secret_arn`, `cognito_client_secret_arn`, `storage_bucket_name`. CodeDeploy agent installed via NixOS user-data shell script: `nix-env -iA nixpkgs.ruby` → `gem install codedeploy-agent` → systemd unit in `/etc/systemd/system/` (writable, persists across `nixos-rebuild`). `user_data_replace_on_change = false` — instance is stateful. Instance tagged `CodeDeployApp=livedata` for CodeDeploy deployment group targeting in #158.

**#152 — Cognito User Pool (KR 8.1 item):** New `terraform/modules/cognito/` module provisions a User Pool (email/password, auto-verified email, 12-char minimum password) and a Cognito Hosted UI domain. App client is configured for `authorization_code` grant only — no `implicit`, no `client_credentials`. Scopes: `openid`, `email`, `profile`. `generate_secret = true` (confidential client). Client secret is stored in Secrets Manager at `${app_name}/cognito/client-secret` as JSON `{"client_id": "...", "client_secret": "..."}` — the app fetches both in one call. Secret ARN is exposed as a Terraform output; secret value is never a Terraform output. `callback_urls` and `logout_urls` are Terraform variables (defaulting to the Render hostname) — KR 8.3 (panoramix) will need to verify these match the Phoenix app's `/auth/cognito/callback` and sign-out routes before applying to production.

**#66 — PubSub broadcast contract for all write paths (KR 2.3):** Two write paths that were missing broadcasts now emit on success. Ratified topic convention: `"measurements:new"` (all measurement sources — manual entry and CSV bulk import) with message `{:measurement_created, %RawMeasurement{}}`, and `"activities:new"` (activity creation) with message `{:activity_created, %Activity{}}`. Both topics are `@module_attribute` constants in their respective context modules; `Measurements.subscribe/0` and `Projects.subscribe_activities/0` are the documented entry points. OKR 3 dashboards consume both by calling the subscribe function in `mount/3` (when connected) and adding a `handle_info` clause that calls `stream_insert`. Broadcast discipline matches `bulk_import.ex`: success only — validation failures and rolled-back transactions are silent. Latency tests use `assert_receive` with a 1 s timeout, well within the KR 2.3 5 s budget (@req: CRCF-21).

**#167 — ingestion_mode column on raw_measurements (KR 2.2, PR #168):** `ingestion_mode` NOT NULL text column added to `raw_measurements`. Two values: `FORM_ENTRY` (manual entry form, `create_raw_measurement/1`) and `CSV_UPLOAD` (bulk CSV import, `BulkImport.import_csv/2`). System-set by the context function — not cast from user params or CSV column data. Intentionally excluded from `content_hash` so CRCF-28 duplicate detection is route-independent: the same measurement via both paths is still a duplicate. Migration backtills existing rows to `FORM_ENTRY`. Surfaced in the expandable audit row in `ActivityShowLive`. The `@valid_ingestion_modes` module attribute in `RawMeasurement` is the canonical extension point for future routes (API push, remote sensing feed). (@req: CRCF-04, CRCF-22, CRCF-28)

**#160 — Cognito OIDC auth integration (KR 8.3, PR TBD):** `assent ~> 0.2` added for `authorization_code` + OIDC. `Livedata.Auth.Secrets` fetches `{"client_id", "client_secret"}` from Secrets Manager via raw `ExAws.Operation.JSON` (`service: :secretsmanager`) — no service-specific package needed. `Livedata.Auth.Cognito` wraps `Assent.Strategy.OIDC`: `authorize_url/0` generates the Hosted UI redirect with PKCE, `exchange_code/2` verifies the callback and returns ID token claims. Session stored under `"cognito_user"` in the existing signed cookie session; `exp` from the ID token enforces expiry inline. `LivedataWeb.UserAuth.on_mount(:ensure_authenticated)` gates `live_session :authenticated` in the router — all app LiveView routes protected, `/auth/cognito/*` public. Mox mock (`CognitoMock`) via `CognitoBehaviour` decouples controller and live tests from real OIDC discovery. Production config (`runtime.exs`) reads `COGNITO_USER_POOL_ID`, `COGNITO_REGION`, `COGNITO_SECRET_NAME`; dev reads optional `COGNITO_CLIENT_ID`/`COGNITO_CLIENT_SECRET` env vars. Terraform callback URL (`/auth/cognito/callback`) matches the Phoenix route — no Terraform change needed.

**#159 — RDS Ecto config with Secrets Manager credential fetch (KR 8.3, PR #170):** `ex_aws ~> 2.5` and `ex_aws_secretsmanager ~> 2.0` added as production deps; `hackney ~> 1.20` promoted to a direct dep (was test-only via `httpoison`). `Livedata.SecretsManager` provides `fetch_db_config!/1` (fetches RDS-managed JSON secret and returns Ecto Repo keyword list: hostname, port, username, password, database) and `fetch_string!/1` (plain-string secrets such as `SECRET_KEY_BASE`); `parse_rds_secret!/1` is public for unit testability. `runtime.exs` prod block: when `DB_SECRET_ARN` is set, calls `Application.ensure_all_started(:hackney)` then `Livedata.SecretsManager.fetch_db_config!/1`; when `SECRET_KEY_BASE_SECRET_ARN` is set, calls `fetch_string!/1` — ARNs are resource identifiers, not credentials, so they are safe as env vars. Falls back to `DATABASE_URL_*` / `SECRET_KEY_BASE` env vars when the ARN vars are absent (backwards-compat with Neon/Docker paths). Note: `#160` fetches the Cognito client secret via raw `ExAws.Operation.JSON` — the two approaches coexist; `#159` does not introduce a second Secrets Manager abstraction for Cognito, which retains `Auth.Secrets` independently.

**#158 — CloudFormation CodeDeploy stack, appspec.yml, and deploy workflow (KR 8.2, PR #169):** `cloudformation/codedeploy.yml` provisions `AWS::CodeDeploy::Application` (`ComputePlatform: Server`, name `a2t-mrv-livedata`), `AWS::CodeDeploy::DeploymentGroup` (name `a2t-mrv-livedata-dg`, targeting `CodeDeployApp=livedata` EC2 tag set in #153, `AutoRollbackConfiguration` on `DEPLOYMENT_FAILURE`, `CodeDeployDefault.AllAtOnce`), and `AWS::IAM::Role` `a2t-mrv-codedeploy-service` with `AWSCodeDeployRole` managed policy. Stack is deployed once via `aws cloudformation deploy --capabilities CAPABILITY_NAMED_IAM`. `appspec.yml` at repo root defines four lifecycle hooks: `ApplicationStop` → `scripts/deploy/stop.sh` (docker compose stop, tolerates not-running); `BeforeInstall` → `scripts/deploy/before_install.sh` (docker login ghcr.io with short-lived token, docker compose pull); `ApplicationStart` → `scripts/deploy/start.sh` (docker compose up -d --no-deps); `ValidateService` → `scripts/deploy/validate.sh` (curl with 12×10 s retry, reads `PHX_HOST` from deploy `.env`). Deploy workflow `deploy-livedata.yml` `deploy` job replaces the SSH step with: configure AWS credentials → write `image_ref` and `ghcr_token` into the revision → zip and upload to `s3://$REVISION_S3_BUCKET/codedeploy-revisions/$SHA.zip` → `aws deploy create-deployment` → `aws deploy wait deployment-successful`. The GHCR token is a short-lived GitHub App token written into the revision zip (S3 private bucket, token expires within minutes of the workflow run) — a Secrets Manager PAT replaces this pattern when a long-lived `AWS_ACCESS_KEY_ID` is available. Rollback is fully automatic: a non-zero `ValidateService` exit fails the deployment, the deployment group's `AutoRollbackConfiguration` restores the previous revision with no manual step. New GitHub Actions secrets needed: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`. New variable: `REVISION_S3_BUCKET` (the existing CRCF storage bucket; the EC2 role already has `s3:GetObject` on it from #153).
