# Build 2: History, Diff, and Publishing to GitHub (45 min)

In this lab you learn to read history, review a change before committing it, and publish the repo to GitHub as your offsite copy.

All commands tested on a Mac on 2026-07-22. Outputs are real captured outputs.

---

## Step 1: Read your history

On **your Mac**, in **~/Projects/pg-ops**:

```bash
git log --oneline
```

`log` lists commits, newest first. `--oneline` shows one line each: short ID plus message.

Expected output (your ID will differ):
```
aa13149 (HEAD -> main) feat: add OLTP PostgreSQL 16 tuning template and gitignore
```

`HEAD` is where you are standing in history - like the current LSN.

## Step 2: Inspect a commit fully

```bash
git show --stat HEAD
```

`show` displays one commit. `--stat` summarizes changed files instead of printing full diffs. `HEAD` means "the latest commit".

Expected output (yours will differ):
```
commit aa1314977060a8e700137bf08a2640aada8c92aa
Author: Happy Afopezi <thedevopsdba@gmail.com>
Date:   Wed Jul 22 23:13:58 2026 -0700

    feat: add OLTP PostgreSQL 16 tuning template and gitignore

 .gitignore                     | 11 +++++++++++
 config/postgresql/oltp-16.conf | 10 ++++++++++
 2 files changed, 21 insertions(+)
```

## Step 3: Make a change and review it BEFORE committing

Open the template and change one parameter you would genuinely tune. In this test run we raised work_mem from 16MB to 32MB:

```bash
vi config/postgresql/oltp-16.conf
```

Find the `work_mem` line, change its value, save and quit with `:wq`.

Now review what changed:

```bash
git diff
```

`diff` compares your working directory against the last commit. Removed lines start with `-`, added lines with `+`.

Expected output (yours will match your edit):
```
diff --git a/config/postgresql/oltp-16.conf b/config/postgresql/oltp-16.conf
index afe9cec..fa32033 100644
--- a/config/postgresql/oltp-16.conf
+++ b/config/postgresql/oltp-16.conf
@@ -2,7 +2,7 @@
 # workload: high-concurrency OLTP, 16GB RAM host
 shared_buffers = 4GB
 effective_cache_size = 12GB
-work_mem = 16MB
+work_mem = 32MB
...
```

This review is the habit that matters most in the whole project. Every commit, for the rest of your career: diff first, then commit.

## Step 4: Stage and commit the change

```bash
git add config/postgresql/oltp-16.conf
```

```bash
git commit -m "perf: raise work_mem 16MB->32MB for OLTP sort-heavy workloads"
```

Expected output (yours will differ):
```
    ░    gitleaks
11:13PM INF no leaks found
[main 8145740] perf: raise work_mem 16MB->32MB for OLTP sort-heavy workloads
 1 file changed, 1 insertion(+), 1 deletion(-)
```

## Step 5: Publish to GitHub

The gh tool is already logged in as your hafopezi10 account. Create the public repo and push in one command:

```bash
gh repo create pg-ops --public --source . --push
```

`--public` because this repo is portfolio. `--source .` uses this folder. `--push` uploads your commits right away.

Expected output (from the test run, where the repo was named pg-ops-guide-test - yours will say pg-ops):
```
https://github.com/hafopezi10/pg-ops
To https://github.com/hafopezi10/pg-ops.git
 * [new branch]      HEAD -> main
branch 'main' set up to track 'origin/main'.
```

Your offsite copy exists. Open the printed URL in a browser and look at your files and history on GitHub. Continue to Build 3.
