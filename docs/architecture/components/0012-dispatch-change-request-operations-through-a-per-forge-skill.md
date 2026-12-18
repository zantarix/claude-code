---
type: Architecture Decision
title: Dispatch Change Request Operations Through a Per-Forge Skill
description: Each forge plugin answers change request operations through one hidden `change-requests` reference skill with a fixed set of operation names, so a skill that opens or reviews a change request names no forge and any forge can join by shipping the skill.
tags: [components, skills, rules, change-requests, forges, plugins]
generated: { by: architecture-curator/claude-opus-5-5, at: 2026-12-18T11:57:20Z }
verified: { by: human:mscharley, at: 2026-12-18T12:15:41Z }
status: Accepted
---

# ADR-0012: Dispatch Change Request Operations Through a Per-Forge Skill

## Status

Accepted (2026-12-18)

## Context

Change requests are handled by skills named for their forge. `github` ships `create-pull-request` and `pr-review-comments`, and `gitlab` ships `create-merge-request`, `mr-review-comments`, and `post-mr-review`. GitHub has no equivalent of `post-mr-review`: its request skill posts a session's `review.md` verbatim as one comment. `upstream` chooses between the two request skills by name, from the enabled plugins and then the `origin` remote, and sends every host other than `github.com` to `create-merge-request`, so a third forge is misrouted to GitLab.

[ADR-0011](0011-dispatch-work-item-operations-through-a-per-tracker-skill.md), decided alongside this decision, separates the tracker from the forge and sends every work item operation through one hidden reference skill per tracker, resolved by a `zantarix` rule. Its `auto-close` operation needs the forge that will merge a change, and nothing in it decides how that forge is found. The [components overview](overview.md) describes how the flows and the reference skills divide today.

## References

- [Extend Claude with skills](https://code.claude.com/docs/en/skills)

## Decision

Change request mechanics will live in forge plugins. A skill outside a forge plugin that opens a change request, or reads or posts its review, will reach the forge only through that forge's reference skill, `<forge>:change-requests`, and will hold no knowledge of any particular forge. Forges are therefore an open set: any plugin, inside or outside this marketplace, joins by shipping the skill.

### One reference skill per forge

Each forge plugin will hold one `change-requests` skill, hidden from the user's `/` menu, that answers a fixed set of operation names the contract lists, and states any operation its forge lacks. Opening a change request is one of them, and it hands over to the forge's own user-facing request skill, which keeps the workflow of opening. [Change Request Contract](change-request-contract.md) carries the contract in full.

The operations cover change requests only, and the contract gives CI, diffs, and merging none.

### Which forge

The `zantarix` rule that resolves the tracker under [ADR-0011](0011-dispatch-work-item-operations-through-a-per-tracker-skill.md) will also resolve the forge, mapping it to the `change-requests` skill whose description names it, under the order in the contract.

A forge the project states will be honoured or refused. Where no `change-requests` skill serves it, every request to that forge will be refused and the missing plugin named, rather than routed to another forge's skill or to the forge's own tools, because a substitute would act on a system the project did not name, with mechanics nobody wrote for it. Where the skill is present, change request operations go through it, and any other request to that forge follows the forge plugin's rules.

### Closing stays with the tracker

Whether a merged change closes a work item remains the tracker's to say, through ADR-0011's `auto-close`: the tracker reads the forge, and a forge plugin's `change-requests` skill never performs a work item operation. `auto-close` is given the forge this decision resolves.

## Consequences

### Positive

- A new forge needs one plugin that implements the contract, and no change to `upstream` or any other caller. That plugin carries a user-facing request skill of its own for `open`.
- Review mechanics for each forge sit in one place, and both forges can post a session review as a review rather than one forge pasting it as a comment.
- Resolving the forge matches the `origin` host against what each installed `change-requests` skill says it serves, so a forge on its own public host is found without the rule knowing its name.

### Negative

- A second contract between plugins, with nothing mechanical to check it, and the same drift risk as the tracker contract: a forge skill that lacks an operation fails only when a caller asks for it.
- Requests outside the three operations, such as CI or merging, still follow each forge plugin's own rules, so a caller needing them is back to forge-specific text.
- `open` hands over to a user-facing skill that owns the whole workflow of opening, so that workflow is written once per forge. A change to it must be repeated in each forge's request skill, and a new forge copies it.
- On GitHub the change request no longer carries the session review exactly as produced. `post-review` reconciles it first and leaves out findings it judges resolved, so the posted record depends on that reconciliation, and what was left out is visible only as a tally.
- A forge plugin's request skill takes closing text from the tracker's `auto-close` and finds the forge through the `zantarix` rule, so a forge plugin depends on `zantarix` as a tracker plugin does.
- A project that states a forge without a `change-requests` skill is refused even for requests the contract has no operation for, such as checking CI, where a best-effort command might have served it.
- Moving review mechanics into the reference skill retires `pr-review-comments`, `mr-review-comments`, and `post-mr-review`, so any habit or external text that invoked them by name must change.
- A project whose forge has no plugin gets a refusal where it could have had a best-effort command, until someone writes the plugin.

### Neutral

- `github` and `gitlab` each now hold two reference skills, one for each role they play, resolved independently.
- ADR-0011's `auto-close` takes the forge this decision resolves, so the two decisions are ratified together or the work item half has no way to find its forge.

## Alternatives Considered

### Keep forge-named skills and branch in each caller

Leave `create-pull-request`, `create-merge-request`, and the review skills as they are, and have each caller choose between them by forge. Rejected because every caller then names every forge it supports, as `upstream` does, and a new forge means editing each caller.

### Hold forge mechanics in the tracker's `work-items` skill

Give each plugin one reference skill for everything it hosts. Rejected because the tracker and the forge are resolved separately and can be different systems: a plugin that serves only a tracker, such as one for JIRA, has no change request operations, and a project whose tracker is JIRA must still reach GitHub's change requests.

### Own the opening workflow in a `zantarix` flow

Keep the workflow of opening a change request in one `zantarix` skill, as ADR-0011 keeps work item flows, and make `open` a mechanics-only operation, with thin forge-named entry points if users still want them. Rejected because opening a change request is a user-facing entry point, named in each forge's own terms: users run `create-pull-request` and `create-merge-request` directly, and the workflow stays with the skill they run. The skills this decision absorbs, by contrast, mostly served the model rather than the user. The cost, a workflow written once per forge, is recorded under Negative.

### Hide the user-facing request skills behind the operation

Move opening a change request wholly into the reference skill and retire `create-pull-request` and `create-merge-request`. Rejected because users run those skills directly, and each owns a workflow — branch checks, the description, the session review — that would otherwise move into hidden reference material. `open` points to them instead.

### Cover the forge's whole surface

Give the contract operations for CI status, diffs, and merging as well. Rejected because no skill needs them through a forge-neutral route today, and each would be an operation every forge plugin must state, implemented or missing, before anything uses it.
