---
name: upstream
description: Commit changes, push the branch, and open a change request — the full "ship this branch" flow.
---

Push the current branch upstream and open a change request. Perform each step in order, stopping and reporting any failures.

## Step 1: Ensure you are on a feature branch

```bash
git branch --show-current
```

If already on a feature branch, proceed to Step 2.

If on `main` or `master`, derive a branch name from the staged/unstaged changes (e.g. `feat/add-upstream-skill`) and create it:

```bash
git checkout -b <branch-name>
```

Tell the user the name of the branch that was created before continuing.

## Step 2: Commit

Run the `/zantarix:commit` skill. If it fails, stop and report the failure before proceeding.

## Step 3: Push

Push the current branch to the remote:

```bash
git push --set-upstream origin $(git branch --show-current)
```

If the push fails (e.g. the branch is behind the remote), report the error and stop — do not force-push.

## Step 4: Open a change request

Find the forge per the `hosting` rule. Load its `<forge>:change-requests` skill with the Skill tool, and follow its `open` operation.
