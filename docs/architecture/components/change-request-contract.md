---
type: Specification
title: Change Request Contract
description: The contract between the skills that open or review a change request and the forge plugins that serve them — the `change-requests` reference skill, its three operation names, how a missing operation is stated, and how the forge is resolved.
tags: [components, skills, rules, change-requests, forges, contract]
generated: { by: architecture-curator/claude-opus-5-5, at: 2026-12-18T11:57:20Z }
status: stable
sources:
  - { resource: "https://code.claude.com/docs/en/skills", id: cc-skills, title: "Extend Claude with skills" }
---

# Change Request Contract

A skill outside a forge plugin that opens a change request, or reads or posts its
review, holds no knowledge of any forge. Each forge plugin answers it through one
reference skill, and this is the contract that skill meets and the order by which
the forge is found
([ADR-0012](0012-dispatch-change-request-operations-through-a-per-forge-skill.md)).
"Change request", "forge", and "tracker" are used as the project's `CONTEXT.md`
defines them. The [Work Item Tracker Contract](work-item-tracker-contract.md) is
its counterpart for trackers, and the two share the hosting statement.

## The reference skill

A forge plugin implements the contract with exactly one skill, named
`change-requests`, so a caller addresses it as `<forge>:change-requests` —
`github:change-requests`, `gitlab:change-requests`, or the same name in a plugin
published outside this marketplace, for Gitea or Bitbucket, for example.

The skill sets `user-invocable: false`, which hides it from the user's `/` menu
and leaves it available to the model.[^cc-skills] Its description names the forge
it serves and the hosts it serves it on, such as `github.com`, because forge
resolution matches the `origin` host against those descriptions. It says that it
holds forge mechanics only.

A forge plugin lists `zantarix` under `dependencies` in its `plugin.json`. Its
request skill finds the forge through the `zantarix` rule `hosting` and takes
closing text from the tracker's `auto-close`, so the plugin is not usable without
`zantarix`.

## Operations

The skill's `SKILL.md` lists these operations by name. A caller names an
operation, never a forge's tools.

| Operation | Covers |
| --- | --- |
| `open` | Open a change request for the current branch. The operation hands over to the forge's user-facing request skill, which owns the workflow: the description, the tracker's closing text, and posting a session review. |
| `review-comments` | Read the review threads of the current branch's change request, with whether each is resolved. |
| `post-review` | Reconcile a session's `review.md` with the pushed head of the change request, then post it as one review: inline comments on the lines the change request touches, and a summary for the rest. |

The user-facing request skills are `github:create-pull-request` and
`gitlab:create-merge-request`. They stay user-facing, and each posts a session
review through its own forge's `post-review`.

An operation the forge cannot perform is listed and stated as missing, never left
out, as in the tracker contract. Where an operation's mechanics live — in the
`SKILL.md`, in one file per operation, or in another skill for `open` — is the
plugin's choice, and a caller names the operation only.

CI status, diffs, and merging are not operations of this contract. The refusal
below still covers them: a stated forge with no `change-requests` skill is refused
for those requests too.

## Finding the forge

The `zantarix` rule `hosting` finds the forge. It reads first the hosting
statement the [Work Item Tracker Contract](work-item-tracker-contract.md#the-hosting-statement)
sets out, and stops at the first step that answers:

1. **The hosting statement** names the forge.
2. **The `origin` remote**, where the description of one `*:change-requests`
   skill names its host. Any other host gives no answer at this step.
3. **One forge plugin.** Exactly one `*:change-requests` skill is available.
4. **The user.** Ask.

A named forge maps to the `*:change-requests` skill whose description names it,
never to a plugin name guessed from the forge's name.

### A stated forge is honoured or refused

Where the project states its forge and no `change-requests` skill is available for
it, every request to that forge is refused and the user is told which plugin is
missing. No request is routed to another forge's skill, nor to the stated forge's
CLI or API directly. Where the skill is available, the three operations go through
it, and any other request to that forge follows the forge plugin's own rules.

The rule covers the project's own code. A skill that names a fixed repository, as
`memory-reconciliation` files in this marketplace on GitHub, uses that repository
as the skill says.

### Rationale

A host name alone does not say which forge software runs there: a self-hosted
GitLab, a GitHub Enterprise host, and a forge no plugin serves look alike from the
URL. The remote therefore answers only where an installed skill claims its host,
which covers the public hosts, and the statement covers the rest.
`/zantarix:init` writes the statement, so an unstated self-hosted forge should be
rare.

Plugin presence comes third and is weak evidence, because `github` and `gitlab`
serve as tracker plugins too: a project that enables one only for its tracker
still offers its `change-requests` skill as a forge candidate.

[^cc-skills]: Extend Claude with skills
