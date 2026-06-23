# Dimension: Stale Branches

Remote branches that have not been touched in longer than the configured threshold, and have no open pull request, are stale. They represent lingering partial work, abandoned experiments, or merged cleanup the prune-merged-branches adapter missed because the PR was closed without merge.

---

## Detection

```bash
# Fetch remote state so timestamps are current
git fetch --prune origin

# List all remote branch names
git branch -r | grep -v 'HEAD\|->' | sed 's|origin/||' | sort
```

For each branch name:

1. **Skip protected branches.** If the name appears in `stale_branches.protected_branches` (config), skip entirely.

2. **Skip branches with open PRs.** A stale PR is Atropos's stale_prs concern, not a stale branch:
   ```bash
   gh pr list --head <branch> --state open --json number --limit 1
   ```
   If the result is non-empty, skip.

3. **Get last commit age.**
   ```bash
   last=$(git log -1 --format="%ci" origin/<branch>)
   ```
   Compute days elapsed between `$last` and `$TODAY`. If age < `stale_branches.stale_branch_days`, skip — not yet stale.

4. **Finding.** Branch is stale. Record it.

---

## Scoring

All findings in this dimension are `weak` — a branch either exceeds the inactivity threshold or it does not. There is no `adequate` or `strong`.

---

## Issue format

**Title:** `[lachesis] stale-branch: <branch-name>`

**Labels:** `lachesis`, `lachesis:stale-branch`

**Body:**

```
## Finding

Branch `<branch-name>` has been inactive for <N> days with no open pull request. If this work is abandoned, Atropos will delete the branch after the configured grace period.

## Evidence

- Last commit: <YYYY-MM-DD> (<N> days ago)
- Open PRs: none

## Suggested action

If the branch is no longer needed, no action is required — Atropos will delete it after the grace period.

To keep the branch: add the `atropos:keep` label to this issue or close it manually.

---
*Filed by lachesis · <TODAY>*
```

---

## Dedup note

Before filing, check for an existing open issue with the same title:

```bash
gh issue list --state open --search "in:title [lachesis] stale-branch: <branch>" --json number --limit 1
```

If one exists, skip. Do not file duplicates.
