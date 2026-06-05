# lachesis

> *She measures the thread. She allots each its length and worth.*

A [Moirai](https://github.com/derrybirkett/moirai) fate agent. Lachesis scores **existing** content across three dimensions — **quality**, **coverage**, **coherence** — files an issue for what falls short, and writes a scorecard to the run summary. She measures where Clotho spins and Atropos cuts.

## What it does

| Dimension | Checks |
|---|---|
| `quality` | **copy-strength** (does the opening lead with an outcome or a deliverable?) · dead-exports · oversized-files · stale-year-markers · component-drift |
| `coverage` | missing-required-fields · thin-entries (empty/stub narrative fields) |
| `coherence` | link-integrity · orphans · ia-drift · copy-drift · metadata-consistency |

Lachesis measures only what **exists**. Content that was never written is Clotho's gap, not a Lachesis finding — the moment it exists, even as an empty stub, its substance becomes Lachesis's to score.

> **Supersedes Curator + Auditor.** As of v0.2.0, Lachesis's `quality` dimension covers Curator's repo-wide code-debt scans and its `coherence` dimension covers Auditor's coherence checks (measured across the whole repo at HEAD, not per-PR-diff). Both agents are retired in favour of Lachesis.

## Install via Moirai

```bash
.moirai/bin/install lachesis
```

Drops `.github/workflows/lachesis.yml` (generated) and `.github/agents/lachesis/config.yml` (tune this).

## Configuration

Lachesis is **inert until you declare your content model**. Edit `.github/agents/lachesis/config.yml`:

```yaml
min_confidence: med
max_issues_per_run: 8

dimensions:
  quality: true
  coverage: true
  coherence: true

quality:
  copy_strength:
    enabled: true
    rubric_path: "docs/FEEDBACK.md"     # the bar Lachesis judges copy against
    fields:
      - { location: "content/case-studies", field: "headlineSentence" }
      - { location: "content/range/range.json", field: "background" }

coverage:
  content_types:
    - name: "case study"
      location: "content/case-studies"
      required_fields: [headlineSentence, outcomes, cover, role, scope]
  thin_fields: [outcome, headlineSentence, background, summary]
  stub_min_chars: 40

coherence:
  link_integrity: true
  orphans: true
```

## Scorecard

Every run writes a scorecard to the GitHub Actions workflow summary — per-dimension counts (`strong` / `adequate` / `weak`) and the lowest-scoring nodes — even when no issues are filed and in dry-run mode. The measurement is always visible.

## Safety

- Lachesis has no Write or Edit tools. It reads the repo and files issues + a scorecard. Nothing else.
- Create `.lachesis-pause` at the repo root to halt all runs.
- Set `dry_run: true` to see the scorecard without filing issues.
- Close any finding with label `lachesis:wontfix` to skip it in future runs.

## Required GitHub labels

```bash
gh label create "lachesis"           --color "6f42c1" --description "Filed by lachesis"
gh label create "lachesis:quality"   --color "d4c5f9" --description "Quality dimension finding"
gh label create "lachesis:coverage"  --color "c5def5" --description "Coverage dimension finding"
gh label create "lachesis:coherence" --color "bfdadc" --description "Coherence dimension finding"
gh label create "lachesis:wontfix"   --color "e1e4e8" --description "Exempt from lachesis measurement"
```

## Part of Moirai

| Fate | Job |
|---|---|
| Clotho | Spins new threads — surfaces what should exist |
| **Lachesis** | **Measures — scores quality, coverage, coherence of what exists** |
| Atropos | Cuts — closes what is done, warns what is stale |
