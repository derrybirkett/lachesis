# Dimension: Coherence

Does the graph *hold together*? Two checks: **link-integrity** and **orphans**. Measured across the whole repo at HEAD — not scoped to a PR diff.

---

## link-integrity

Internal links and routes that do not resolve.

### Detection

Scan content and source in `scan_paths` for internal references:
- MDX / markdown links: `[text](/internal/route)` and `<Link href="/internal/route">`.
- Frontmatter route fields: `relatedEssays`, `relatedLabs`, `legacyUrl`, and similar that hold internal paths.
- Anchor links: `#heading-slug`.

For each internal reference:
1. **Route exists?** Resolve the path against the app's route tree (`app/**/page.tsx`, `[slug]` dynamic segments backed by the data that supplies those slugs) and against content files it maps to. A reference to `/work/selected/<slug>` must have a backing case study or narrative; `/ideas/thoughts/<slug>` must have a backing thought, etc.
2. **Anchor exists?** For `#heading`, the target heading must be present in the destination doc.

A reference whose target does not resolve is a finding.

### Confidence

- `high` — the route has no possible backing file/slug anywhere.
- `med` — the route *might* resolve via a dynamic segment you cannot fully trace; prefer not to file unless confident.

### Evidence format

```
- `content/case-studies/<slug>.mdx:NN` — relatedEssays "/ideas/thoughts/foo" → no thought with slug `foo`
```

### Boundary note

A link pointing at a **whole content node that should exist but was never written** is Clotho's gap if the intent is clearly to author it. Link-integrity here covers references that are simply **wrong or stale** — the target was renamed, removed, or mistyped. When in doubt, prefer coherence (fix the link) for free-text links and Clotho (write the thing) for first-class structured references. Do not file both.

---

## orphans

Content that exists but is unreachable.

### Detection

- **Orphan content files** — an MDX file under a content directory that is reachable from **no** route, index, or nav. Resolve by checking whether its slug is surfaced by any `getAll*`/index function, listed in any nav, or linked from any page.
- **Orphan assets** — an image under `public/` (or the declared asset root) referenced by no content or source file.

### Confidence

- `high` — zero references found anywhere after a full grep.
- `med` — referenced only dynamically (slug built from a string); prefer not to file.

### Threshold

Orphan assets are noisy in large `public/` trees — only file when `coherence.orphans` is enabled AND the asset is under a path the config marks as content-bearing (`coherence.asset_roots`). Default: report orphan **content files** but not loose assets unless `asset_roots` is set.

### Evidence format

```
- `content/notes/draft-xyz.mdx` — slug `draft-xyz` surfaced by no index, route, or nav
```

### Suggested action

> `<file>` exists but nothing links to it. Either wire it into the relevant index/nav, or remove it if it is abandoned.

---

## ia-drift

Mismatches between routes, navigation, and indexes — the information architecture has drifted out of sync.

### Detection

- **Route not surfaced** — an `app/**/page.tsx` route (or a dynamic `[slug]` backed by content) that appears in **no** nav and **no** index page.
- **Nav points at nothing** — a nav entry whose target route does not exist.
- **Index out of sync** — an index/listing page missing entries that exist on disk, or listing entries that no longer exist.

### Confidence

- `high` — nav entry → a route that plainly does not exist; index lists a slug with no backing file.
- `med` — a route that *might* be intentionally unlisted (utility/legal pages); prefer not to file unless clearly orphaned from the IA.

### Evidence format

```text
- `app/work/recent/page.tsx` — route exists but appears in no nav or index
- `components/Nav.tsx:24` — nav link "/approach/teams" → no such route
```

### Suggested action

> The IA references and the filesystem disagree here. Reconcile: add the route to nav/index, fix the nav target, or remove the dangling entry.

---

## copy-drift

Cross-document prose that has fallen out of sync — the coherence counterpart to the quality dimension's copy-strength.

### Detection

- **Removed/renamed entity still mentioned** — an identifier (client, product, slug, person) removed or renamed in one place but still referenced in prose elsewhere.
- **Conflicting positioning** — the same thing described with materially different positioning across pages (e.g. a title or tagline that contradicts another page).
- **Stale time-bound phrasing** — "currently", "recently", "this year" attached to facts older than ~6 months, or specific dates that have passed.
- **Project copy-rule violations** — violations of copy rules the consuming repo declares (e.g. in `AGENTS.md`). Read those rules if present and check against them.

### Confidence

- `high` — a removed entity still named in prose; a clearly passed "currently" claim.
- `med` — positioning that is *arguably* inconsistent; judgment call. Prefer not to file unless confident.

### Evidence format

```text
- `app/about/page.tsx:31` — "currently leading the redesign" — work shipped 8 months ago
- `content/case-studies/foo.mdx:12` — refers to "Acme" which was renamed "Beta" in range.json
```

### Suggested action

> This prose has drifted from the current state / from copy elsewhere. Update it to match, or reconcile the conflicting positioning.

---

## metadata-consistency

Structural coherence of frontmatter and identifiers (distinct from `coverage`, which checks whether required fields are *present*; this checks whether what is present is *well-formed and unique*).

### Detection

- **Malformed dates** — date fields that do not parse, or use an inconsistent format vs the rest of the corpus.
- **Duplicate slugs or titles** — two entries sharing a slug (routing collision) or an identical title where uniqueness is expected.
- **Inconsistent / duplicate tags** — tag values that are near-duplicates (`ux` vs `UX` vs `ux-research` used interchangeably) where a controlled vocabulary exists.

### Confidence

- `high` — duplicate slug (hard collision); unparseable date.
- `med` — near-duplicate tags / title similarity; judgment call.

### Evidence format

```text
- `content/case-studies/foo.mdx` + `bar.mdx` — both declare slug `foo` (routing collision)
- `content/thoughts/baz.mdx:4` — `date: "Jan 2026"` does not match ISO format used elsewhere
```

### Suggested action

> Normalise this metadata: make the date well-formed, dedupe the slug/title, or align the tag to the controlled vocabulary.
