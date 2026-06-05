# Changelog

## v0.1.0 — 2026-06-05

Initial release — focused subset of the three-dimension architecture.

- **quality** — copy-strength (outcome-vs-deliverable scoring against a declared rubric) + dead-exports
- **coverage** — missing-required-fields + thin-entries (empty/stub narrative fields)
- **coherence** — link-integrity + orphans
- Whole-repo, scheduled measurement (not PR-diff scoped)
- Per-node scoring (`strong` / `adequate` / `weak`); scorecard written to the run summary every run
- `observe` trust — reads the repo, files issues, writes the scorecard; never edits, commits, or mutates
- Fires on adequacy only; absent content belongs to Clotho
- Dedups against the open issue queue by stable `[lachesis] <dimension>:` title prefix
- `lachesis:wontfix` exemption label
- Kill switch via `.lachesis-pause`, dry-run via `dry_run: true`, `max_issues_per_run` cap
- Inert by default — empty content-model config files nothing until opted in

### Not yet (deferred to v0.2.0+)

- Full Curator parity in `quality` (oversized-files, stale-placeholders, component-drift)
- Full Auditor parity in `coherence` (ia-drift, copy-drift, metadata-consistency)
- PR-diff mode
- Retirement of Curator and Auditor follows once parity lands
