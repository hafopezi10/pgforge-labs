# pgForge Project 1: Git - PostgreSQL Operations Source of Truth

Build **pg-ops** - the versioned home for every config template, script, and runbook you own. Git is PITR for your files: every commit is a restore point.

**Environment:** your Mac (local). No servers needed.
**Time:** 2-3 weeks at 10 hrs/week.
**Follows:** CBUSI (Concepts, BUILD, USE, SURVIVE, Interview).

## Phases

| Phase | File | Time |
|-------|------|------|
| Concepts | `concepts/01-git-for-dbas.md` | 20 min |
| BUILD 1 | `build/01-repo-scanner-first-commit.md` | 60 min |
| BUILD 2 | `build/02-history-diff-github.md` | 45 min |
| BUILD 3 | `build/03-branch-pr-tag.md` | 45 min |
| USE | `use/01-judgment-exercises.md` | 60 min |
| SURVIVE 1 | `survive/01-revert-bad-change.md` | 30 min |
| SURVIVE 2 | `survive/02-credential-leak.md` | 45 min |

## Important Notes from Testing

All commands tested on Happy's MacBook Pro, 2026-07-22. git 2.50.1 (Apple Git-155), gitleaks 8.30.1, gh 2.83.2. Full captured output: `test-results.txt`.

- **gitleaks allowlists AWS's documented example keys.** `AKIAIOSFODNN7EXAMPLE` commits cleanly with "no leaks found". To prove the scanner works, use a realistic token pattern (a fake `ghp_...` GitHub token gets blocked with `leaks found: 1`, exit 1).
- **git-filter-repo removes the `origin` remote on purpose** after a purge. You must `git remote add origin ...` again and force push. The guide covers this.
- **filter-repo rewrites commit IDs.** After the purge, the same revert commit changed from `1acdd71` to `cb4c398`. Old IDs in your notes stop matching - expected.
- **Git does not track empty directories.** After the leaked file was purged, its `scripts/` folder disappeared entirely.
- **The gitleaks banner prints on every commit.** The little ASCII art plus "no leaks found" is normal, not an error.
- **`gh repo delete` needs an extra permission** (`delete_repo` scope) that the default gh login does not have. Test repos must be deleted in the GitHub web UI, or run `gh auth refresh -h github.com -s delete_repo` once.

## Done when

- [ ] github.com/hafopezi10/pg-ops is public with a README explaining the layout
- [ ] Scanner proven: a realistic fake token is BLOCKED (you watched exit 1)
- [ ] At least 2 sanitized templates + 1 runbook + 1 decision doc, all landed via PRs
- [ ] v1.0.0 tag pushed
- [ ] SURVIVE 1 done and timed (write the number down)
- [ ] SURVIVE 2 postmortem committed
- [ ] Concepts checkpoint answerable from memory
- [ ] One final AI-assisted PR (ask Claude to improve your README) with YOUR written review notes on its output
