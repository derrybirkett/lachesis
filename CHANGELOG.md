# Changelog

## v0.2.0 — 2026-06-05

Full parity with Curator and Auditor — Lachesis now supersedes both.

- **quality** gains: `oversized-files`, `stale-year-markers`, `component-drift` (duplicate/deprecated components, inline styles vs design tokens)
- **coherence** gains: `ia-drift` (nav/route/index mismatches), `copy-drift` (stale entities, conflicting positioning, stale time-bound phrasing, project copy-rule violations), `metadata-consistency` (malformed dates, duplicate slugs/titles, inconsistent tags)
- Coherence is measured across the **whole repo at HEAD** — a strict superset of Auditor's schedule-mode (per-PR) coherence
- New config toggles for each check; all enabled by default
- **Curator and Auditor are retired** in the consuming repo in favour of Lachesis

### Still deferred

- PR-diff mode (per-PR latency). Not required for retirement — both predecessors ran in schedule mode, which whole-repo measurement supersedes.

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
