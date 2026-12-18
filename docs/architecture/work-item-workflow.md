---
type: Specification
title: Work-Item-to-Merge Workflow
description: How the shipped skills compose into the intended path from a work item reference to an open pull or merge request, and the sequencing constraints that path deliberately imposes.
tags: [cross-cutting, workflow, skills, work-items, review, shipping]
generated: { by: architecture-curator/claude-opus-5-5, at: 2026-12-18T11:58:55Z }
status: stable
---

# Work-Item-to-Merge Workflow

Two skills bookend the intended path — `/zantarix:implement-work-item` takes a
work item reference to an agreed plan, and `/zantarix:upstream` takes finished work
to an open pull or merge request. `/zantarix:implement-ticket` remains as a
deprecated alias of the first, hidden from the model, so existing invocations
still work. Between and beneath them, several other skills and a number of rules
fire. This describes how they compose and, more usefully, the constraints the
composition imposes on purpose.

"Tracker" and "forge" are used as the project's `CONTEXT.md` defines them: the work
item lives in the tracker, and the pull or merge request opens on the forge. One
project can use a different system for each.

The review stage is [ADR-0001](orchestration/0001-review-dynamic-workflow.md)'s,
how intake and shipping reach the tracker is
[ADR-0011](components/0011-dispatch-work-item-operations-through-a-per-tracker-skill.md)'s,
and how shipping reaches the forge is
[ADR-0012](components/0012-dispatch-change-request-operations-through-a-per-forge-skill.md)'s.
See [Where nothing governs](#where-nothing-governs) for the rest.

## The path

| Stage | Driven by | Produces |
|---|---|---|
| Intake | `/implement-work-item` steps 1–3 | work item context, clarified scope |
| Planning | plan mode, or `/plan-adr` | an approved plan, sometimes an ADR |
| Implementation | the plan | the change |
| Verification | `/verify-code`, `/zantarix:review` | fixed critical and major findings |
| Shipping | `/upstream` | branch, commit, push, PR or MR |

## Intake

Intake begins with `zantarix:get-work-item-context`, which is read-only. It
resolves the tracker through the `zantarix` rule `hosting`, under the order in the
[Work Item Tracker Contract](components/work-item-tracker-contract.md) — the
reference's own form, then the project's hosting statement, then the one tracker
plugin enabled, then the user — because GitHub and GitLab share `#N` notation and the
tracker need not be the forge. Once the tracker is known, the `origin` remote
supplies the owner and repository only where the tracker shares its host. On GitLab the sigil is honoured strictly: `#`
is a work item, `!` a merge request, `&` an epic, and they can share a number.

It then fetches the work item **with its comments and linked items** through the
tracker's `fetch` operation, and reports the context back without changing
anything.

Only then does intake write to the tracker. The tracker's `status` operation sets
the work item to the `started` stage, named as the contract names it rather than
in the tracker's own values. Where that changes the work item, it is also assigned
to the user. Where the tracker cannot represent `started`, or already shows it, as
an open GitHub issue does, nothing changes and nothing is assigned.

The hosting statement that resolution consults sits in instructions the session
loads at start — `.claude/rules/project-hosting.md`, another project rule, or
`CLAUDE.md` — so resolving the tracker does not break the read prohibition below.
A statement in a path-scoped rule would not be loaded at this point, and so would
not be found.

### Local reads are forbidden until planning begins

Nothing in the repository may be read before plan mode is entered — no source, no
schemas, no ADRs. This is the least obvious constraint in the workflow and the
easiest to erode, and it serves two purposes that a reader of the rule alone would
not recover.

The first is order of influence: the work item should shape the plan before the code
does. An agent that has already read the implementation arrives at planning with
the existing design's assumptions in hand, and tends to scope the work as a
variation on what exists rather than as what was asked for.

The second is which model does the thinking. Under a split-model configuration —
`opusplan` and its equivalents — plan mode runs a more capable model than ordinary
turns. Exploration is the part of this workflow that most rewards capability, so
the prohibition exists to move the session across that boundary **before** the
expensive thinking starts, rather than spending a weaker model on the survey and
handing plan mode a partial understanding it did not form.

That second reason is why the rule is written as a hard prohibition rather than a
preference. Read as "avoid unnecessary reads", it invites the judgement that a
little orientation first is harmless; the point is not to minimise reading but to
cross into plan mode early, and any read before the boundary has already spent the
wrong model on the work.

## Planning

Plan mode is entered directly. Any `CONTEXT.md` or `CONTEXT-MAP.md` is read first,
so the conversation uses the project's own vocabulary rather than generic terms.

Exploration then happens, and only afterwards is the question asked: does this
work introduce a new architectural surface, require choosing between alternatives
with meaningfully different trade-offs, or commit to a cross-cutting pattern?

### `/plan-adr` is never the entry point

If the answer is yes, `/plan-adr` is invoked *from inside* plan mode, carrying the
work item context and exploration findings. It is never how planning starts. Entering
through it presupposes the answer to the question exploration exists to settle, and
the criteria cannot be applied against a codebase nobody has looked at yet.

Under the architecture regime `/plan-adr` applies the materiality gate before
scoping an ADR at all: work already covered by a ledger entry is planned as a
specification update delegated to the curator, with no ADR, and contested
materiality goes to the user rather than being settled.

### The plan carries two things forward

A plan must name the work item it implements, so the reference is still in context
when the change is committed and its request opened, and the closing text can be
asked for then. It must also end with `/verify-code` and then `/zantarix:review`.

Where an ADR is involved, the plan states that acceptance is **not** part of
implementation. Ratification is a human gate and the work proceeds while the ADR is
`Proposed`; a plan that schedules acceptance has misunderstood the lifecycle.

## Verification

`/zantarix:review` fans every discovered reviewer over the change and fixes
critical and major findings in one pass. It has **no re-run loop** by design:
breadth comes from per-reviewer partitioning rather than repetition, and the human
review is the verifying gate. The skill's job is to clear the obvious before that
gate, not to converge on its own.

Its output lands under `.reviews/<session>/`, and the session path is surfaced into
the conversation. That handoff is deliberately conversational — downstream skills
read the path from the transcript rather than scanning the filesystem, because
`.reviews/` accumulates folders from every branch and a search would surface a
stale one.

## Shipping

`/zantarix:upstream` runs four steps and stops on any failure.

1. **Branch.** If on `main`, derive a feature branch and say so before continuing.
2. **Commit** via `/zantarix:commit`, which verifies, adds a changeset if the
   change is releasable, stages by name, and writes a Conventional Commit
   summarising *why*. Where the commit completes a work item, its closing text
   comes from the tracker's `auto-close` operation, given the forge that will
   merge the change as the `hosting` rule finds it. Where it does not, the work item is named only in the form
   that operation allows, if at all.
3. **Push**, never force.
4. **Open the change request** through the `open` operation of the forge's
   `change-requests` skill, on the forge the `hosting` rule finds under the
   [Change Request Contract](components/change-request-contract.md). `upstream`
   names no forge. The operation hands over to the forge's own request skill,
   whose description takes its closing text and mentions from `auto-close` in the
   same way as the commit, given the same forge.

Where `auto-close` answers "none" — the tracker is not on the merging forge, or
the work item is of a kind no change can close, such as a GitLab epic — neither the
commit nor the request carries closing text, and the user is told that the work
item must be moved to `done` after the merge.

The request skills complete the loop back to verification through their forge's
`post-review` operation, which reconciles the session's `review.md` against the
pushed head and posts it as one review with inline comments — on GitHub a single
review, on GitLab a batched draft-note review.

## Other entry points

Two flows act on a work item without leading into planning, and both end in the
hidden `zantarix:write-work-item`, which drafts the work item to a shared template,
shows the draft for the user's approval, and writes it to the tracker.

- `/zantarix:create-work-item` checks the code and runs a `deep-dive` with the user,
  then writes a new work item.
- `/zantarix:rescope-work-item` gathers the work item's context through
  `get-work-item-context`, checks the code, runs a `deep-dive`, then rewrites the
  work item in place.

Intake suggests `rescope-work-item` when a work item is vague, stale, or
contradicts itself, and never starts it: the rescope reads the codebase, which
intake may not. Either flow's result can enter this path afterwards through
`implement-work-item`. They reach the tracker through the same contract as
intake.

## Where nothing governs

Only the review stage, the tracker dispatch at intake and in the closing text at shipping, and the forge dispatch that opens the change request rest on decisions. The rest of this
path — the intake order, the read prohibition, the planning fork, the shipping
sequence — is established by skill and rule text alone, with no ADR admitting any
of it and no constraint-ledger entry covering it.

That is worth stating plainly rather than leaving implicit. Several of these are
real constraints on how the project works, and the read prohibition in particular
forecloses an approach a plausible evolution might want. They are recorded here as
current behaviour; whether any should be admitted as constraints is a materiality
question nobody has put.
