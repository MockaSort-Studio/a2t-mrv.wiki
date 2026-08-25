# [mergio] #108 — Remove redundant MIX_ENV attr from mixRelease

**Date:** 2026-08-25
**Issue:** MockaSort-Studio/a2t-mrv#108

---

## What was broken

`devenv container build livedata` failed at the Nix evaluation stage with:

```
error: The `env` attribute set cannot contain any attributes passed to derivation.
The following attributes are overlapping:
  - MIX_ENV: in `env`: "prod"; in derivation arguments: "prod"
```

The build never reached compilation.

## Root cause

`pkgs.beamPackages.mixRelease` in nixpkgs (`pkgs/development/beam-modules/mix-release.nix`) accepts a `mixEnv` parameter (default `"prod"`) and internally constructs:

```nix
env = {
  MIX_ENV = mixEnv;
  ...
};
```

`devenv.nix` line 47 passed `MIX_ENV = "prod"` as a top-level attribute of the `mixRelease { ... }` call. Because `MIX_ENV` is not a recognised `mixRelease` parameter, Nix forwarded it as a raw derivation attribute — colliding with the `env.MIX_ENV` that `mixRelease` generated internally. Both sides resolved to `"prod"`, so this was purely a naming collision, not a value conflict.

The attribute `MIX_ENV` was never a valid direct argument to `mixRelease`. The correct spelling — had an override been needed — would have been `mixEnv`. Since the default is already `"prod"`, no argument is needed at all.

## Fix applied

Deleted the `MIX_ENV = "prod";` line from the `livedataRelease` derivation in `devenv.nix`. No replacement is required: `mixRelease`'s `mixEnv` parameter already defaults to `"prod"` and will produce the correct `env.MIX_ENV` internally.

## Risk and verification

**Risk:** If a future nixpkgs update changes `mixRelease`'s `mixEnv` default away from `"prod"`, removing the explicit value would silently switch the build environment. This is low probability — `"prod"` is the canonical default and a change would be a breaking change in nixpkgs — but it would be invisible without a failing build.

**Verification:** The issue body confirms `mixEnv ? "prod"` as the parameter signature from the actual nixpkgs source. The PR-gate build check introduced by #104 will catch any future deviation at CI time rather than at deploy time, which is the correct safety net for this risk.

**Validation loop disclosure:** `devenv container build livedata` is not executable in the Hall dispatch environment (no devenv shell, no Nix sandbox). The fix was verified by reading the source — both the nixpkgs `mix-release.nix` signature (as confirmed in the issue) and the `devenv.nix` call site. The PR-gate check (#104) is the intended verification vehicle for this fix.

// Mergio 🤘 — one redundant line, one collision gone, pipeline can breathe again
