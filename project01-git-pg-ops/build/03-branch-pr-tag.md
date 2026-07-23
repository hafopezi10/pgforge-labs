# Build 3: Branches, Pull Requests, and Tags (45 min)

From now on, `main` is production. Every change goes through a branch and a pull request (PR), reviewed by you acting as the second DBA. This lab walks the full loop once, then tags your first baseline.

All commands tested on a Mac on 2026-07-22. Outputs are real captured outputs.

---

## Step 1: Create a feature branch

On **your Mac**, in **~/Projects/pg-ops**:

```bash
git switch -c feature/add-dw-template
```

`switch -c` creates a new branch and moves you onto it - your zero-cost dev copy. Branch naming: `feature/`, `fix/`, or `docs/` prefix plus a short description.

Expected output:
```
Switched to a new branch 'feature/add-dw-template'
```

## Step 2: Add a second template on the branch

Create a data-warehouse tuning profile (or copy and clean another real template of yours):

```bash
vi config/postgresql/dw-16.conf
```

Put in your real DW tuning values (bigger work_mem, parallel workers, and so on). Save and quit with `:wq`.

```bash
git add config/postgresql/dw-16.conf
```

```bash
git commit -m "feat: add data-warehouse tuning template"
```

Expected output (yours will differ):
```
    ░    gitleaks
11:14PM INF no leaks found
[feature/add-dw-template 2992f83] feat: add data-warehouse tuning template
 1 file changed, 7 insertions(+)
 create mode 100644 config/postgresql/dw-16.conf
```

## Step 3: Push the branch to GitHub

```bash
git push -u origin feature/add-dw-template
```

`-u origin <branch>` pushes the branch and links it to GitHub, so future pushes from this branch are just `git push`.

Expected output:
```
remote:
remote: Create a pull request for 'feature/add-dw-template' on GitHub by visiting:
remote:      https://github.com/hafopezi10/pg-ops/pull/new/feature/add-dw-template
remote:
To https://github.com/hafopezi10/pg-ops.git
 * [new branch]      feature/add-dw-template -> feature/add-dw-template
branch 'feature/add-dw-template' set up to track 'origin/feature/add-dw-template'.
```

GitHub itself is suggesting the pull request. We will create it from the command line instead.

## Step 4: Open the pull request

```bash
gh pr create --fill
```

`--fill` uses your commit message as the PR title and body.

Expected output (a URL - yours will differ):
```
https://github.com/hafopezi10/pg-ops/pull/1
```

## Step 5: Review it like a second DBA

Open that URL in your browser. Click the "Files changed" tab. Read the diff line by line and ask: would I approve this if a junior DBA sent it? This 60 seconds of review is the entire point of the PR habit.

## Step 6: Merge and clean up

Back in **Terminal**:

```bash
gh pr merge --squash --delete-branch
```

`--squash` lands the whole branch as ONE clean commit on main. `--delete-branch` removes the branch afterward, local and remote.

Expected output (yours will differ):
```
Updating 8145740..1bf5818
Fast-forward
 config/postgresql/dw-16.conf | 7 +++++++
 1 file changed, 7 insertions(+)
 create mode 100644 config/postgresql/dw-16.conf
```

Confirm you are back on main and synced:

```bash
git switch main
```

```bash
git pull
```

Expected output:
```
Already on 'main'
Your branch is up to date with 'origin/main'.
Already up to date.
```

## Step 7: Tag the first baseline

A tag is a NAMED restore point - like a labeled recovery target. Releases get tags.

```bash
git tag -a v1.0.0 -m "first reviewed baseline: OLTP + DW templates, scanner, ignore rules"
```

`-a` makes an annotated tag: it stores who, when, and why - not just a label.

```bash
git push origin v1.0.0
```

Expected output:
```
To https://github.com/hafopezi10/pg-ops.git
 * [new tag]         v1.0.0 -> v1.0.0
```

You can always return to exactly this state with `git checkout v1.0.0`.

BUILD is complete. Repeat the branch-PR-merge loop for every future change: one runbook and one decision doc through the loop are part of the done-when checklist. Then move to the USE exercises.
