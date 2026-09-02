_Author: Panoramix 🧪_
_Date: 2026-09-02_
_Issue: MockaSort-Studio/a2t-mrv#65_

---

## 1. Introduction

### Problem Statement

The platform has one ingestion path: one measurement at a time through the manual entry form. Field campaigns produce tens to hundreds of readings in a single session; loading them one-by-one is impractical and error-prone. There is no bulk ingestion path.

### Goals

- Accept a CSV file containing multiple raw measurements against a chosen activity
- Validate the entire file before writing anything; reject the batch wholesale if any row fails (CRCF-27)
- Detect and reject duplicate rows within the uploaded batch (CRCF-28)
- Detect and reject rows that duplicate an already-stored measurement (CRCF-28)
- Report per-row, per-field validation errors so the submitter knows exactly what to fix (CRCF-38)
- Broadcast each inserted measurement on the KR 2.3 PubSub topic

---

## 2. Background

From #64 the codebase provides:

- `raw_measurements` hypertable with `content_hash` unique constraint and append-only trigger
- `Livedata.Measurements` context: `create_raw_measurement/1`, `content_hash/4`, `insert_dedup/1`
- `Livedata.Measurements.Entry` embedded schema: structured provenance (method, lat, lon, crs), values_json validation
- `Livedata.Measurements.RawMeasurement` schema and changeset
- `Livedata.Fixtures.measurement_fixture/3` for tests

The upload UI hangs off the activity workbench (`ActivityShowLive`), which already renders a disabled "Upload file" button.

**Content-hash uniqueness under TimescaleDB:** The unique index on `(content_hash, measured_at)` does not translate to a changeset error because per-chunk index names differ at runtime. Duplicates raise `Ecto.ConstraintError`. The existing `insert_dedup/1` helper handles this for single rows; the bulk path must handle it at the `Ecto.Multi` level.

---

## 3. Use Cases

| ID | Stakeholder | Action | Success Criterion |
|---|---|---|---|
| UC-1 | Developer | Uploads a valid CSV against an activity | All rows inserted; success flash shown; measurements appear in activity list |
| UC-2 | Developer | Uploads a CSV with one invalid row | Zero rows written; row number, field, and message shown for each failing row |
| UC-3 | Developer | Uploads a CSV with two identical rows | Batch rejected; duplicate-within-file error reported |
| UC-4 | Developer | Uploads a CSV containing a row that matches an existing measurement | Batch rejected; duplicate-against-existing error reported |

---

## 4. Data Model Mapping

### CSV column contract

| Column | Required | Type | Maps to |
|---|---|---|---|
| `measured_at` | yes | ISO 8601 datetime | `RawMeasurement.measured_at` |
| `method` | yes | string | `provenance.method` (CRCF-16) |
| `latitude` | yes | float | `provenance.latitude` (CRCF-16) |
| `longitude` | yes | float | `provenance.longitude` (CRCF-16) |
| `crs` | no | string | `provenance.crs` (default: EPSG:4326) |
| `values_json` | yes | JSON object string | `RawMeasurement.values` |

`activity_id` and `source_type = MANUAL_ENTRY` are fixed at upload time, not in the CSV.

---

## 5. System Design

### Approach

Three new modules, each with a single responsibility:

1. **`Livedata.Measurements.CsvParser`** — Parses raw CSV bytes, validates the header, returns a list of row-tagged attribute maps or a list of errors.
2. **`Livedata.Measurements.BulkImport`** — Validates all rows through `Entry.changeset`, detects batch-internal duplicates by content_hash, builds an `Ecto.Multi` for all-or-nothing insert, catches `Ecto.ConstraintError` at the multi level for against-existing dedup, broadcasts on success.
3. **`LivedataWeb.MeasurementUploadLive`** — `allow_upload/3` for CSV only (max 5 MB), renders progress, displays per-row errors.

```mermaid
flowchart TD
    U[Upload form] -->|file bytes| CsvParser
    CsvParser -->|row attrs list| BulkImport
    BulkImport -->|Entry.changeset per row| Validation
    Validation -->|errors| ErrorReport[Display per-row errors]
    Validation -->|valid rows| DedupeHash[Compute content_hash per row]
    DedupeHash -->|duplicate set| BatchDedupError[Batch-internal duplicate error]
    DedupeHash -->|no internal dups| Multi[Ecto.Multi insert all]
    Multi -->|ConstraintError| DBDedupError[Against-existing duplicate error]
    Multi -->|ok| Broadcast[PubSub broadcast each row]
    Broadcast --> Success[Success flash]
```

### Alternatives considered

**Option A: Extend `MeasurementEntryLive`** — Rejected. That file is 422 lines, already over the 200-line ceiling. Adding upload state, upload error display, and `allow_upload` lifecycle would push it to ~550 lines.

**Option B: Single bulk_import.ex > 200 lines** — Rejected. Splitting CSV parsing from transaction logic gives two focused, testable units.

### Error return shape

```elixir
{:error, [%{row: pos_integer(), field: atom(), message: String.t()}]}
```

Row numbers are 1-based (header = row 0, first data row = row 1), matching what a developer sees in a spreadsheet.

---

## 6. Verification Criteria

| # | Criterion | How to prove |
|---|---|---|
| V-1 | Valid CSV → all rows inserted | `Repo.aggregate(RawMeasurement, :count)` equals row count after upload test |
| V-2 | One invalid row → zero rows written | Same aggregate == 0 after test |
| V-3 | Batch-internal duplicate → rejected | Two identical rows in CSV → error response, count == 0 |
| V-4 | Against-existing duplicate → rejected | Pre-seed one measurement, upload CSV with same values → error, count unchanged |
| V-5 | Error report identifies row + field | Error struct contains `row:`, `field:`, non-empty `message:` |
| V-6 | PubSub broadcast fires on success | `Phoenix.PubSub.subscribe/2` before upload, assert `receive {:measurement_created, _}` |

---

## 7. Open Points

None. All decisions are resolvable from the existing codebase and issue scope.

---

## Appendix: Feasibility Analysis

**`Entry.changeset/2`** validates provenance (lat/lon/method/crs) and values_json; the bulk path calls it per row with a synthesised param map — identical to what the manual form does. No changes to `Entry`.

**`content_hash/4`** in `Livedata.Measurements` is already public and deterministic; the bulk path calls it per row after `Entry` validation passes.

**`Ecto.Multi`** collects one `Repo.insert` per row under a unique key (`row_N`). On error, the Multi returns `{:error, failed_key, failed_changeset, completed_changes}` — the transaction rolls back automatically, satisfying CRCF-27.

**TimescaleDB `Ecto.ConstraintError`:** The existing `insert_dedup` pattern wraps `Repo.insert` in a rescue clause. The Multi path uses `Ecto.Multi.run/3` per row so each insert can be individually rescued — or, alternatively, the whole multi is wrapped in `Repo.transaction` with the same rescue. The chosen approach is per-row rescue inside `Ecto.Multi.run/3`.
