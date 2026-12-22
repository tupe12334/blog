---
layout: post
title: "Stop blaming pull requests for changes they did not make: compare against the merge base"
date: 2026-12-22
---

A pull request check that asks "did this change break something?" runs on two versions of the code: before and after. If "before" is the current tip of the base branch, a fix that lands there after you branch off makes your pull request look like it broke the very thing it never touched.

## What happened

A pull request check was meant to report only new failures: rules that fail on the head and pass, or do not exist, on the base. The first version took the base branch commit as "before". Code review caught the flaw before the merge: if the base branch fixes a failing rule after the branch point, the check blames the pull request for it.

The fix was to ask GitHub for the merge base of the two commits, and to run the "before" side there.

## See the difference yourself

Save this as `demo.sh` in an empty folder and run `bash demo.sh`. It builds a small repository where the main branch fixes a problem after a feature branch starts.

```sh
git init -q -b main demo && cd demo
git config user.email you && git config user.name you

echo "name=app" > app.conf
git add app.conf && git commit -qm "start: no timeout yet"

git switch -qc feature
echo "hello" > notes.txt
git add notes.txt && git commit -qm "unrelated change"

git switch -q main
echo "timeout=30" >> app.conf
git commit -qam "main fixes the missing timeout"

check() { git show "$1:app.conf" | grep -q '^timeout=' && echo pass || echo fail; }

echo "head:       $(check feature)"
echo "base tip:   $(check main)"
echo "merge base: $(check "$(git merge-base main feature)")"
```

Output:

```
head:       fail
base tip:   pass
merge base: fail
```

Against the base tip, the result goes from pass to fail, so the feature branch looks guilty. Against the merge base, it goes from fail to fail: an old problem, not a new one.

## Use it in your check

In a local clone that has the history of both branches (a shallow clone may not):

```sh
git fetch origin
BEFORE=$(git merge-base origin/main HEAD)
git worktree add --detach ../before "$BEFORE"
```

Replace `main` with the branch the pull request targets. Run your check in `../before` and in your current folder, then report only what is new.

Without a clone, use the GitHub compare API. Set the first three values:

```sh
OWNER=your-org REPO=your-repo PR=123

BASE=$(gh pr view "$PR" -R "$OWNER/$REPO" --json baseRefOid -q .baseRefOid)
HEAD_SHA=$(gh pr view "$PR" -R "$OWNER/$REPO" --json headRefOid -q .headRefOid)

BEFORE=$(gh api "repos/$OWNER/$REPO/compare/$BASE...$HEAD_SHA" --jq .merge_base_commit.sha)

gh api "repos/$OWNER/$REPO/tarball/$BEFORE" > before.tar.gz
gh api "repos/$OWNER/$REPO/tarball/$HEAD_SHA" > after.tar.gz
```

Note the three dots in the compare path.

## Test it

Add a test case where the base branch fixes a failure after the branch point. The expected report is empty. A check that reads the base tip fails this test.
