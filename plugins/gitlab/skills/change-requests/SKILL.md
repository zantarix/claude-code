---
name: change-requests
description: |-
  GitLab forge mechanics for change requests (merge requests) on gitlab.com and
  self-hosted GitLab: open, review-comments, and post-review. Load it for any of
  these operations on a GitLab merge request. It holds mechanics only.
user-invocable: false
---

This skill is the GitLab implementation of the forge contract. GitLab calls a change request a merge request. Each operation has its own entry. Read the file for your operation before you act. Do not act from this index alone.

| Operation | Where | Covers |
| --------- | ----- | ------ |
| `open` | Invoke the `gitlab:create-merge-request` skill with the Skill tool | Open a merge request for the current branch, with the tracker's closing text and the session review |
| `review-comments` | [review-comments.md](review-comments.md) | Diff and general discussion threads of the current branch's merge request, with resolution status |
| `post-review` | [post-review.md](post-review.md) | Reconcile a `review.md` with the pushed head, then post it as one batched draft-note review |

## Shared facts

- Use the GitLab MCP tools, per the `prefer-gitlab-mcp` rule. Get the project path from `origin`, and use it as `project_id`.
- Respect the sigil in a reference, per the `ref-notation` rule. `!N` is a merge request. `#N` is a work item.
