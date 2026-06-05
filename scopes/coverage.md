# Dimension: Coverage

Which existing entries are *thin*? Two checks: **missing-required-fields** and **thin-entries**. Both fire only on nodes that **exist** — a node that was never created is Clotho's gap, not a coverage finding.

---

## missing-required-fields

For each content type in `coverage.content_types`, a config entry declares:
- `name` — human label (e.g. "case study")
- `location` — directory (e.g. `content/case-studies`)
- `required_fields` — fields every entry of this type must have, non-empty

### Detection

For each file under `location`:
1. Parse its frontmatter (MDX) or object shape (JSON/TS data).
2. For each field in `required_fields`, check it is **present and non-empty**.
   - Empty string, empty array, `null`, or a whitespace-only value counts as missing.
3. Each missing required field on an existing entry is a finding.

### Threshold & confidence

- Confidence is `high` — presence/absence of a declared field is unambiguous.
- Group multiple missing fields on one entry into a single issue (one issue per entry, not per field).

### Evidence format

```
- `content/case-studies/<slug>.mdx` — missing required fields: `outcomes` (empty array), `cover.alt` (empty)
```

### Suggested action

> `<slug>` is missing fields its content type requires: `<list>`. Fill them so the entry renders completely and carries the evidence the type promises.

---

## thin-entries

Entries whose narrative fields **exist but are empty or stub-length** — the case our seam with Clotho assigns here (Clotho owns the missing file; Lachesis owns the empty field inside an existing file).

### Detection

For each content type, read the fields in `coverage.thin_fields` (e.g. `outcome`, `headlineSentence`, `background`, `summary`). Flag a field that is:
- present but empty / whitespace, **or**
- a stub: below `coverage.stub_min_chars` characters (default 40), or obvious placeholder text (`TBD`, `Coming soon`, `lorem ipsum`, `placeholder`).

### Threshold & confidence

- Empty or placeholder → `high`.
- Below stub length but non-empty → `med` (judge whether it is genuinely thin or just terse-but-complete; prefer not to file terse-but-complete copy).

### Evidence format

```
- `content/range/range.json` (entry `<slug>`) — `outcome` is empty
- `content/case-studies/<slug>.mdx` — `headlineSentence` is a 12-char stub ("Coming soon")
```

### Suggested action

> `<slug>` has empty/stub narrative fields: `<list>`. These render as blank or placeholder on the page. Write them, or hide the entry until they are ready.

### Boundary note

If the **entire file** is absent, do not file here — that is Clotho. Coverage only measures fields inside files that exist.
