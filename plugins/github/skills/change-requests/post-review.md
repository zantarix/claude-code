# Post a review to a GitHub pull request

Publish an existing review (`.reviews/<session>/review.md`) to the current branch's
GitHub pull request as one cohesive review.

## Inputs

- **Review path**: use the `review.md` path supplied by the caller or already known from this
  conversation. If none is known, ask the user. Never scan `.reviews/` — it accumulates stale
  folders from other branches and sessions.
- **Repository and PR number**: use the ones supplied by the caller (e.g.
  `github:create-pull-request`), if any. Pass `-R OWNER/REPO` to every `gh` call.

## Key fact: post a *review*, not loose comments

Submit one review through `POST /repos/{owner}/{repo}/pulls/{number}/reviews` with a `comments`
array. GitHub creates the review and all its inline comments atomically, with one notification.

- `event` is always `COMMENT`. Never `APPROVE` or `REQUEST_CHANGES` — approving or blocking is
  the human's call.
- Do **not** use `gh pr comment` or `POST /pulls/{number}/comments` per finding — those post
  individually, which is the opposite of a review.

## Why reconciliation is mandatory

The review was produced against an *earlier* state of the code. Since then, fixes have been
applied, so:

- **Line numbers have drifted.** A finding citing `foo.rs:272` may now live at `foo.rs:427`
  because lines were inserted above it. Never trust the cited line number — re-locate the code.
- **Findings may be incidentally resolved.** A fix for one finding (or an unrelated edit) can
  silently resolve another. The review's `[x]`/`[ ]` markers reflect the moment of writing, not
  now. Re-read the current code for every finding you intend to post.

## Step 1: Identify the PR and its head commit

```bash
git branch --show-current
gh repo view --json nameWithOwner --jq .nameWithOwner   # only if the caller gave no repo
gh pr list -R OWNER/REPO --head "<branch>" --state all --json number,url,state,headRefOid
```

Resolve `OWNER/REPO` from `gh`'s own default repository, never by parsing `origin`: in a fork
the two differ, and `origin` then names a different repository from the one `gh` targets. If
`gh` cannot pick one unambiguously (several remotes and no default — `gh repo set-default
--view` is empty), ask the user. Take `OWNER` and `REPO` for the API calls below from the
selected PR's `url`.

If the caller supplied a PR number, use it. Otherwise use the single open PR; if several PRs
match (a reused branch name) or none is open, ask the user which one rather than guessing.

`headRefOid` is the **pushed** commit the PR points at; the PR diff is from it, not your working
tree. If you have unpushed local commits, either push first or reconcile line numbers against
`git show <headRefOid>:<path>`. State which you did. Re-fetch `headRefOid` after any push and
never reuse a SHA or line number from earlier in the session.

**PR state does not block this.** Reviews can be submitted on merged and closed PRs; say so in
the summary body so readers know it is a for-the-record review rather than a merge gate.

## Step 2: Get the anchorable lines

Unlike GitLab, GitHub only accepts an inline comment on a line **inside a diff hunk** (changed
lines plus their surrounding context). Any other line is rejected with a `422`. Fetch the patch
the PR actually shows:

```bash
gh api "repos/OWNER/REPO/pulls/NUMBER/files" --paginate \
  --jq '.[] | {filename, status, patch}'
```

Once every page is collected, re-fetch the PR's `headRefOid`. If it differs from the one
reconciled against in Step 1, a push landed mid-fetch and the patches may mix two heads:
restart from Step 1. Submitting with `commit_id` (Step 6) pins the review, not this fetch.

Each file's `patch` holds its hunks (`@@ -oldStart,oldCount +newStart,newCount @@`). A line is
anchorable if it falls within a hunk's new-file range (`side: RIGHT`) or old-file range
(`side: LEFT`, for deleted lines). A file with no `patch` (binary, or too large for GitHub to
render) has no anchorable lines.

## Step 3: Reconcile each finding

For every finding in the review:

1. **Re-locate** the cited code in the pushed tree (grep the symbol/text the finding describes,
   not the stale line number). Record the current `path:line`.
2. **Re-verify** the issue still exists by reading the current code. If a later fix resolved it,
   mark it **resolved** and drop it — even if the review marked it open.
3. **Classify location** against Step 2:
   - Unresolved **and** the line is inside a hunk → inline comment (Step 4).
   - Unresolved **but** outside every hunk (an untouched region of a changed file, or a file the
     PR did not change) → summary body (Step 5), with its `path:line`.
   - Resolved → omit entirely.

Report the tally (posted inline / deferred to summary / dropped-as-resolved) so the human can
sanity-check.

## Step 4: Build the inline comments

Each entry in the `comments` array:

```json
{ "path": "<file>", "line": <line>, "side": "RIGHT", "body": "<text>" }
```

- Added or context line → `side: "RIGHT"` and the **new-file** line number. This is the common
  case, so no old/new line arithmetic is needed.
- Deleted line → `side: "LEFT"` and the **old-file** line number.
- Multi-line range → add `start_line` (and `start_side`); both ends must sit in the same hunk.

Keep each comment's text faithful to the original finding. Take the severity from the finding's
section heading, and the reviewer and chunk from its trailing `(reviewer <name>, chunk <id>)`
annotation (findings from reviews written before that annotation carry only `(chunk <id>)`:
omit the reviewer rather than guess). To
offer a committable fix, embed a ```` ```suggestion ```` fenced block in the body; it replaces
the line (or `start_line`–`line` range) the comment anchors to.

## Step 5: Build the summary body

The review's `body` field. Include:

- The review's summary table (reviewer / chunk / severity counts), verbatim, introduced as the
  **pre-fix** counts: it was rendered before fixes were applied, so it will not match the
  findings posted.
- The still-unresolved findings that could not be anchored (Step 3), each with its `path:line`
  — note explicitly that they concern code outside this PR's diff.
- The post-reconciliation tally from Step 3 (posted inline / in this summary / dropped as
  resolved), so the pre-fix table above is explained.

End with the attribution sign-off required by the org agent-role rule:

```text
---
:robot: Submitted by Claude Code on behalf of this user.
```

## Step 6: Submit the review

Write the payload to a file in the scratchpad (never inline a large body into the shell command)
and submit it:

```bash
jq empty <payload.json> && \
  gh api "repos/OWNER/REPO/pulls/NUMBER/reviews" --method POST --input <payload.json>
```

```json
{
  "commit_id": "<headRefOid>",
  "event": "COMMENT",
  "body": "<summary body>",
  "comments": [ { "path": "...", "line": 1, "side": "RIGHT", "body": "..." } ]
}
```

Always pass `commit_id` so the comments anchor to the head you reconciled against, not whatever
the head becomes mid-flight.

The call is atomic: if one comment's `path`/`line`/`side` is invalid, GitHub rejects the whole
request (`422 ... Line could not be resolved`) and posts nothing. Fix the offending entry — or
move that finding to the summary body — and resubmit; there is no half-published state to clean
up. Report the review URL (`html_url` in the response) and the tally from Step 3.
