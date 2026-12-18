---
name: feedback-verify-context-starting-state-against-head
description: Before writing an ADR's Context, check each "the skills today do X" claim against the committed tree, not only the working tree, because the caller's uncommitted drafts are not the project's starting state.
metadata:
  type: feedback
---

Check every starting-state claim in a Context against `git show HEAD:<path>` (or `git ls-files`) as well as the working tree, and name uncommitted material as what it is.

**Why:** a delegating session often stages imported or half-written files before asking for the ADR, and a Context generalised from them records a history the project never had — which becomes immutable at acceptance.

**How to apply:** during orientation, run `git status --short` and sort the files the brief names into committed, modified, and untracked. Describe untracked ones as brought in or proposed, and describe the committed ones from HEAD. Pair this with [[feedback-recheck-working-tree-before-build-status]], which covers the overview side.
