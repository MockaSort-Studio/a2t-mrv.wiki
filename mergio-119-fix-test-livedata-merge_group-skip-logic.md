# [mergio] #119 — Fix test-livedata's skip logic for merge_group events

**Date:** 2026-08-25
**Issue:** MockaSort-Studio/a2t-mrv#119

---

## What was broken

The `Check for livedata changes` step in `test-livedata.yml` was gated with `if: github.event_name == 'pull_request'`. On `merge_group` events, the step was skipped entirely, leaving `steps.changes.outputs.skip` unset (empty string). Since empty string `!= 'true'` evaluates to true, the full ~8min Elixir test suite ran unconditionally on every merge queue entry, regardless of whether `livedata/**` or any watched path was touched.

## Root cause

Two interacting problems:

1. The `if:` condition on `Check for livedata changes` excluded `merge_group`, so the output was never set on queue runs.
2. `github.base_ref` is not populated on `merge_group` events — a naive extension of the condition would produce an empty base and an invalid `git diff` invocation. The correct base for merge_group diffs is `github.event.merge_group.base_sha`.

## Fix applied

Extended the `if:` condition to `github.event_name == 'pull_request' || github.event_name == 'merge_group'`, and branched the diff base inside the `run:` script:

- On `merge_group`: `base="${{ github.event.merge_group.base_sha }}"`
- On `pull_request`: `base="origin/${{ github.base_ref }}"` (unchanged)

The watched path list (`livedata/`, `devenv.nix`, `devenv.lock`, the workflow, the composite action) is unchanged. The `skip` output is now correctly set in both event contexts, and the `elixir-test` step's `if: steps.changes.outputs.skip != 'true'` guard behaves correctly in both.

## Risk and verification

**Risk:** On merge_group, HEAD is a synthetic merge commit. Using `base_sha...HEAD` targets the delta the PR adds on top of the queue base — which is the right scope, but if `base_sha` ever points to a commit not present in the shallow clone, the diff would fail. `fetch-depth: 0` (already set) prevents this entirely by ensuring the full history is available.

**Verification:** Cannot run a live merge_group trigger in this environment. The pattern matches the documented `github.event.merge_group` payload and mirrors how `loc-check.yml` branches on `${{ github.event_name }}` inside a `run:` block, which is confirmed working in production.

// Mergio 🤘 — skip logic extended, queue no longer pays the full suite tax
