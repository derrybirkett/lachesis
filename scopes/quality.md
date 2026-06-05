# Dimension: Quality

Is what exists *good*? Two checks: **copy-strength** (the signature check) and **dead-exports** (code hygiene).

---

## copy-strength

Assess each content node's headline / opening copy against the rubric the consuming repo declares in config (`quality.copy_strength.rubric_path`, e.g. `docs/FEEDBACK.md`). Read that rubric first — it is the bar. Do not invent your own.

### What to read

For each content type listed in `quality.copy_strength.fields`, pull the opening copy. Typical examples (declared in config, not hard-coded here):
- case studies → `headlineSentence`
- range/work entries → `background`

### The core test: outcome vs deliverable

The rubric's central principle: copy should lead with **what changed for users or the business**, not **what was made**. Score each opening line:

| Rating | Pattern |
|---|---|
| `strong` | Leads with an outcome or the problem→action→result arc. Names what moved (behaviour, adoption, revenue, speed, risk, capability). |
| `adequate` | Mixed — gestures at impact but buries it behind the deliverable, or states the problem without the result. |
| `weak` | Leads with the deliverable ("I built…", "I redesigned…", "I introduced…"). No outcome named. |

Examples of `weak` openings (from the rubric):
- "I built a design system."
- "I led the redesign of Pipeline Explorer."
- "I introduced design tokens."

The reframe to point at:
- "I reduced duplication across teams and improved delivery velocity."
- "Pipeline Explorer reduced cognitive load for engineers managing delivery pipelines…"

### Threshold & confidence

- File for `weak` openings. For `adequate`, file only if `min_confidence` is `low` (i.e. the repo wants aggressive coverage).
- Confidence is `high` when the opening plainly leads with a deliverable verb and names no outcome; `med` when it is mixed.

### Evidence format

```
- `content/case-studies/<slug>.mdx:NN` — headlineSentence leads with the deliverable ("I led the redesign of X"); names no user or business outcome.
```

### Suggested action

> The opening of `<slug>` describes what was made, not what changed. Rewrite to lead with the outcome — what moved for users or the business — then use the deliverable as evidence. Pattern: problem → action → result.

---

## dead-exports

Exported symbols (functions, types, constants, components) with no references anywhere in the scanned paths.

### Detection

```bash
npx ts-prune --ignore "(test|spec|__tests__|\.d\.ts)" 2>/dev/null
```

If `ts-prune` is unavailable, grep for `^export ` across `scan_paths` and cross-reference usages.

### LLM verification (skip these — not dead)

1. Next.js framework exports: `export default function Page`, `export const metadata`, `generateStaticParams`, `generateMetadata`.
2. MDX-served components passed via a `components` prop.
3. Re-export barrels (flag the whole barrel only if it is itself unused).
4. Dynamic / string-based references (`require(path)`, components built from strings).

### Threshold

File only if **≥ `quality.dead_exports.threshold` unused exports in a single file** (default 3), or 1–2 that are all `high` confidence.

### Evidence format

```
- `lib/foo.ts:42` — `formatThing` (no imports found; not a framework or MDX export)
```
