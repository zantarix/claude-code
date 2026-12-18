---
name: work-items
description: |-
  GitHub tracker mechanics for issues: fetch, create, update, types, links,
  comments, status, and auto-close. Load it for any GitHub issue operation. It holds
  mechanics only. For a whole workflow on a work item, use the `zantarix`
  work item flow skills.
user-invocable: false
---

This skill is the GitHub implementation of the work item tracker contract. On GitHub, a work item is an issue. Use the `gh` CLI. Add `--repo <owner>/<repo>` when the issue is not in the repository of the `origin` remote.

## fetch

```bash
gh issue view <N> --json number,title,body,state,stateReason,url,issueType,labels,assignees,milestone,projectItems,parent,subIssues,blockedBy,blocking,comments
```

`gh issue view` does not return "relates to" or "duplicate of". Get them with GraphQL:

```bash
gh api graphql -f query='query{repository(owner:"<owner>",name:"<repo>"){issue(number:<N>){relatesTo(first:50){nodes{number title state}} duplicateOf{number title}}}}'
```

For the parent, each sub-issue, and each linked issue, get the title, body, and state with `gh issue view`.

## create

```bash
gh issue create --title "<title>" --body-file <file> --type "<type>" --label "<label>" --assignee "<login>" --milestone "<name>" --parent <N> --blocked-by <N> --blocking <N>
```

- Write the body to a file and pass `--body-file`. This keeps the markdown unchanged.
- Repeat `--label` for each label. Use only labels from `gh label list`.
- A child work item is a create with `--parent`. It becomes a sub-issue.
- Record the returned URL. Add "relates to" links with the `links` operation.

## update

```bash
gh issue edit <N> --title "<title>" --body-file <file> --add-label "<label>" --remove-label "<label>" --milestone "<name>" --parent <N>
```

- `--add-label` and `--remove-label` change only the labels that you name. To replace all labels, remove the old ones and add the new ones.
- `--add-assignee` and `--remove-assignee` change the assignees. Use `@me` for the current user.
- `--remove-parent` and `--remove-milestone` clear those fields.

## types

Issue types are set by the organisation. Set one with `--type "<name>"` on `gh issue create` or `gh issue edit`. Remove it with `gh issue edit <N> --remove-type`. List the types with `gh api graphql -f query='query{repository(owner:"<owner>",name:"<repo>"){issueTypes(first:50){nodes{name}}}}'`. If the repository has no issue types, do not set a type.

## links

| Relationship | Add | Remove |
| ------------ | --- | ------ |
| Parent and child | `gh issue edit <child> --parent <parent>` | `gh issue edit <child> --remove-parent` |
| Blocked by | `gh issue edit <N> --add-blocked-by <M>` | `gh issue edit <N> --remove-blocked-by <M>` |
| Blocking | `gh issue edit <N> --add-blocking <M>` | `gh issue edit <N> --remove-blocking <M>` |
| Relates to | GraphQL `addRelatesTo` | GraphQL `removeRelatesTo` |
| Duplicate of | `gh issue close <N> --duplicate-of <M>` | GraphQL `unmarkIssueAsDuplicate` |

`addRelatesTo` takes node IDs. Get them with `gh issue view <N> --json id`:

```bash
gh api graphql -f query='mutation{addRelatesTo(input:{issueId:"<node ID>",relatedIssueId:"<node ID>"}){clientMutationId}}'
```

Marking a duplicate also closes the issue at the `duplicate` stage.

## comments

- **Read.** Use the `comments` field of `gh issue view`.
- **Post.** Use `gh issue comment <N> --body-file <file>`.

## status

GitHub issues have no native status field beyond the state. Map the stage of the work item tracker contract to the state:

| Stage | GitHub |
| ----- | ------ |
| `triage`, `ready`, `started`, `blocked` | Open. GitHub cannot tell these stages apart, so setting one on an open issue changes nothing. A closed issue is at a later stage. Leave it closed, per the `work-item-stages` rule. Reopen it with `gh issue reopen <N>` only when the user directs it. |
| `done` | `gh issue close <N> --reason "completed"` |
| `duplicate` | Follow the duplicate row in `links`. It closes the issue. |
| `wont-do` | `gh issue close <N> --reason "not planned"` |

A status on a GitHub Projects board is a project field, not an issue field. This skill does not cover it.

## auto-close

A caller gives the issue and the forge that will merge the change. Answer with the closing text and the mention rule.

- **The forge is GitHub, on the host of the issue.** Use `Closes #N` for an issue in the repository of the pull request. Use `Closes owner/repo#N` for an issue in another repository. Put it in the pull request body, and as a footer line in a commit that completes the issue. GitHub closes the issue when the change reaches the default branch.
- **The forge is another system.** The answer is "none". GitHub cannot close an issue from a change on another forge.
- **Mention rule, when the forge is GitHub on the host of the issue.** A mention that does not close is allowed. Use `(#N)`, or `(owner/repo#N)` for an issue in another repository. For example, use it in the subject of a commit that does not complete the issue.
- **Mention rule, when the forge is another system.** Use the full URL of the issue. A short reference links to an unrelated object on that forge.
- GitHub closes an issue when any form of close, fix, or resolve comes before its reference, for example `Fixed #N` or `Resolves #N`. Do not put any of these words before a reference that must stay open.
