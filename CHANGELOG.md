# Changelog

The `v1` tag points at the latest `v1.x.y`. Versions before v1.8.0 are on the
[releases page](https://github.com/johnhenry/workflows/releases).

## v1.8.0

No input is removed and no existing default changes, but two things behave
differently for callers of `@v1` that change nothing.

### Changed

- **A version that npm shows late no longer fails the publish run.**
  `verify-published`, and `npm-publish.yml` which uses it, still poll for 10
  minutes. Then they give a warning and poll for up to 20 more minutes before
  they fail. A version that never appears fails after 30 minutes instead
  of 10. (#24)
  - New `verify-published` input `late-minutes` (default `"20"`) and new
    `npm-publish.yml` input `verify-late` (same default). `"0"` is the old
    behaviour.
  - If your job has its own `timeout-minutes`, leave room for both periods,
    or the job limit ends the run without the table of missing versions.
- **`pypi-publish` signs and uploads PEP 740 attestations.** They are made with
  the job's own OIDC identity. If signing fails, the run stops before anything
  is uploaded, so a re-run is safe. New input `attestations` (default
  `"true"`); `"false"` uploads without them. (#19, #25)

### Fixed

- `verify-published` polled forever when `timeout-minutes` or
  `interval-seconds` was not a number, such as `10m`. It now ends at once with
  an error (exit 2). The same goes for `late-minutes`.

### Docs

- README: CI on the "Version Packages" PR waits for approval; how to approve or
  re-run it, and which held run counts. (#11, #26)
