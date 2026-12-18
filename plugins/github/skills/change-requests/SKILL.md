---
name: change-requests
description: |-
  GitHub forge mechanics for change requests (pull requests) on github.com: open,
  review-comments, and post-review. Load it for any of these operations on a GitHub
  pull request. It holds mechanics only.
user-invocable: false
---

This skill is the GitHub implementation of the forge contract. GitHub calls a change request a pull request. Each operation has its own entry. Read the file for your operation before you act. Do not act from this index alone.

| Operation | Where | Covers |
| --------- | ----- | ------ |
| `open` | Invoke the `github:create-pull-request` skill with the Skill tool | Open a pull request for the current branch, with the tracker's closing text and the session review |
| `review-comments` | [review-comments.md](review-comments.md) | Review threads of the current branch's pull request, with resolution status |
| `post-review` | [post-review.md](post-review.md) | Reconcile a `review.md` with the pushed head, then post it as one review |

## Shared facts

- Find the repository from `gh`'s own default repository (`gh repo view --json nameWithOwner`), not from `origin`. Pass `-R OWNER/REPO` to every `gh` call.
- A `#N` reference on GitHub can name an issue or a pull request. They share one number sequence in a repository.
