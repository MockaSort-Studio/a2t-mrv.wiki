# [mergio] #87 — devenv container build: livedata + Postgres/PostGIS/TimescaleDB + Caddy

_Author: mergio 🤘_
_Date: 2026-08-24_

---

## 1. Introduction

### Problem Statement

The livedata Phoenix app has no deployment path that produces a container image from `devenv.nix`. The existing `livedata/Dockerfile` is a hand-written multi-stage build targeting the Render/Neon cloud setup. The Terraform-provisioned VM (issue #86, closed) exists but has nothing running on it: no container image derived from the nix environment, no self-hosted Postgres (PostGIS + TimescaleDB), no TLS termination, and no orchestration.

### Goals

- A `containers.livedata` block in `devenv.nix` producing an OCI image via `devenv container build`, entrypoint is the compiled Mix release, not the dev toolchain
- Self-hosted Postgres 16 with PostGIS and TimescaleDB, data directory on the EBS volume mounted at `/data`
- Caddy reverse proxy with automatic ACME/Let's Encrypt TLS
- A runbook for first-time VM setup and manual bring-up

---

## 2. Background

### Relevant context

- `devenv.yaml` already declares `nix2container` and `mk-shell-bin` inputs — the plumbing `devenv container build` requires is in place
- The EBS volume is provisioned at `/dev/sdf` by Terraform (issue #86); a filesystem and mount point are needed before Postgres data can land there
- `livedata/config/runtime.exs` unconditionally sets `ssl: true` on the Ecto Repo for Neon compatibility; a local Postgres container without TLS configured will reject this
- The Mix release overlay scripts (`bin/start` → `bin/migrate` → `bin/seed` → `bin/server`) are already present in `livedata/rel/overlays/bin/`
- The app uses `esbuild` and `tailwind` Mix packages that download OS-specific binaries at `mix assets.setup` — these downloads are unavailable in the Nix sandbox

### Explicit gaps (out of scope)

- Automated deploy trigger on push (Item C)
- GitHub Actions CI/CD for image build and push
- Kubernetes or any cloud-native orchestration

---

## 3. Use Cases

| UC | Actor | Action | Success criteria |
|----|-------|--------|-----------------|
| UC-1 | Operator | Runs `devenv container build livedata` | OCI image produced; no hand-written Dockerfile involved |
| UC-2 | Operator | Runs `docker compose up -d` on the VM | All three services (postgres, livedata, caddy) start; `https://<domain>/` returns 200 |
| UC-3 | End user | Registers a project through the UI | Row written to Postgres on EBS via PostGIS; project appears in UI |
| UC-4 | Operator | Inspects `docker volume inspect` / `df -h /data` | Postgres data is on `/data/postgres` (EBS), not root disk |

---

## 4. System Design

### Approach

Three containers on the VM via Docker Compose, communicating over an internal Docker network. Postgres data is bind-mounted from the EBS volume. Caddy handles ACME certificate acquisition and terminates TLS; it reverse-proxies to the livedata container on port 4000.

The OCI image is built using `pkgs.beamPackages.mixRelease` in `devenv.nix`, producing only the compiled release and its Nix-tracked runtime dependencies — not the Elixir/Erlang toolchain. JavaScript and CSS assets are compiled during the Nix build using `pkgs.esbuild` and `pkgs.tailwindcss` (nixpkgs-provided binaries), bypassing the `mix assets.setup` download step that would fail in the sandbox.

```mermaid
flowchart LR
    Internet -->|:80 :443| Caddy
    Caddy -->|reverse_proxy :4000| livedata
    livedata -->|DATABASE_URL postgres:5432| Postgres
    Postgres --> EBS[(EBS /data/postgres)]

    subgraph "Docker Compose — internal network"
        Caddy
        livedata
        Postgres
    end
```

### Why this approach

**`devenv container build` over hand-written Dockerfile:** Satisfies the acceptance criteria; keeps prod image derivable from `devenv.nix`, so a change to the nix environment flows to the container.

**`timescale/timescaledb-ha:pg16-all` for Postgres:** Bundles both TimescaleDB and PostGIS in one image. The alternative (separate postgis + timescaledb init scripts) requires custom init SQL and is more fragile.

**Caddy over nginx + certbot:** Automatic ACME with zero cert renewal config; single-binary reverse proxy; ships as an official Docker image.

**`beamPackages.mixRelease` for the container derivation:** Standard nixpkgs pattern for BEAM releases. Requires a `fetchMixDeps` fixed-output derivation with a known hash — the hash is a placeholder (`lib.fakeHash`) that must be computed on first build and committed. This is expected Nix workflow, not a defect.

**Assets via nixpkgs esbuild/tailwindcss:** `mix assets.setup` downloads OS binaries at build time; this fails in the Nix sandbox (no network). Using nixpkgs-provided binaries is the standard nixpkgs pattern for such tools.

**`DATABASE_SSL=false` for local Postgres:** `runtime.exs` sets `ssl: true` for Neon compatibility. Local Postgres on Docker without TLS configured will reject verify-peer connections. A `DATABASE_SSL` env var (default `"true"`) allows the Compose deployment to set `"false"` without breaking Neon.

---

## 5. Verification Criteria

| # | Criterion | How to verify |
|---|-----------|---------------|
| V-1 | Image built via `devenv container build`, not Dockerfile | `devenv container build livedata --copy` completes; `docker image inspect livedata:latest` shows no layer from `hexpm/elixir` or `debian` base |
| V-2 | App reachable over HTTPS with valid certificate | `curl -sS -o /dev/null -w '%{http_code}\n' https://<domain>/` returns `200`; cert issuer is Let's Encrypt |
| V-3 | Project registration succeeds end-to-end | Register a project in the UI; verify row in `livedata_prod.projects` via `psql` |
| V-4 | Postgres data on EBS | `docker inspect a2t-mrv-postgres-1 | jq '.[].Mounts'` shows Source `/data/postgres`; `df -h /data` shows the EBS volume |
| V-5 | Migrations run on boot | `docker logs a2t-mrv-livedata-1` shows migration output before server start |

---

## 6. Open Points

| # | Open Point | Impact | Resolution path |
|---|-----------|--------|----------------|
| 1 | `fetchMixDeps` hash unknown without running `nix build` | `devenv container build livedata` fails on first run with hash mismatch; operator must update `devenv.nix` | Run `devenv container build livedata`, read the `got:` hash from the error, commit the update |
| 2 | `pkgs.tailwindcss` version in nixpkgs rolling may not match `4.1.12` exactly | CSS bundle may differ slightly from dev; v3 CLI syntax differs significantly from v4 | `nix eval nixpkgs#tailwindcss.version` on the VM; if v3, substitute `pkgs.nodePackages."@tailwindcss/cli"` |

---

## 7. Appendix

### Feasibility: `beamPackages.mixRelease` in devenv.nix

- `devenv.yaml` already includes `nix2container` (the OCI layer builder) and `mk-shell-bin` — `devenv container build` depends on both
- `pkgs.beamPackages.mixRelease` is a `stdenv.mkDerivation` wrapper; `configurePhase` symlinks `mixFodDeps` to `deps/`; `buildPhase` runs `mix compile`; `installPhase` runs `mix release` and installs to `$out`
- Asset build in `postBuild` (after compile, before release) uses `$PWD/deps` as `NODE_PATH` for esbuild to resolve phoenix/phoenix_live_view JS; no compiled BEAM output needed at that stage
- `livedata/rel/overlays/bin/{start,migrate,seed,server}` are included in the release via `mix release --overwrite`; the overlay scripts use `cd -P -- "$(dirname -- "$0")"` which works correctly when `/bin/start` is the entrypoint

// Mergio 🤘 — this pipeline has solid bones; the only dirt is the fakeHash placeholder, which is the cost of reproducibility
