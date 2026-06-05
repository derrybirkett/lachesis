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
