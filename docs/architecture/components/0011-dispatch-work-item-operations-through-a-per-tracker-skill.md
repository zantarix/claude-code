---
type: Architecture Decision
title: Dispatch Work Item Operations Through a Per-Tracker Skill
description: Work item flows live in `zantarix` skills that know no tracker, and each tracker plugin answers them through one hidden `work-items` reference skill with a fixed set of operation names, so tracker knowledge is written once per tracker.
tags: [components, skills, rules, work-items, trackers, plugins]
generated: { by: architecture-curator/claude-opus-5-5, at: 2026-12-18T11:58:55Z }
verified: { by: human:mscharley, at: 2026-12-18T12:13:03Z }
status: Accepted
---

# ADR-0011: Dispatch Work Item Operations Through a Per-Tracker Skill

## Status

Accepted (2026-12-18)

## Context

`zantarix` has one work item flow, `implement-work-item`, and it branches in prose: on GitLab it moves the work item's status through GitLab's own rule, and on GitHub it does nothing. Two further flows, brought in from another project, gather a work item's context and rescope a work item, and each carries its own section per tracker, with GitHub's `gh` commands beside GitLab's work-item tools. Every new flow written this way repeats the same tracker knowledge. The `gitlab` plugin holds GitLab's mechanics in four skills of its own and in several rules, and the `github` plugin holds none.

A **tracker** and a **forge** can be different systems in one project. The skills choose a platform from which plugin is active and fall back to the `origin` remote, and neither tells the tracker apart from the forge: a project that hosts its code on GitHub and keeps its work items in JIRA has the `github` plugin active and a GitHub remote, and no route to its work items.

GitHub Issues now records sub-issues, blocked-by relationships, and duplicates natively, and offers a "relates to" relationship in public preview. The judgment in the `gitlab` plugin's rules to record relationships as native links, and pre-work as child work items, therefore applies to GitHub too. Those rules ship in the `gitlab` plugin, so a project that enables only `github` does not receive them.

Skills from different plugins share the user's `/` menu, and a skill can be hidden from that menu while it stays available to the model. The [components overview](overview.md) describes where a component's content lives and what each kind costs in context.

## References

- [Extend Claude with skills](https://code.claude.com/docs/en/skills)
- [Connecting issues and multi-select field support](https://github.blog/changelog/2026-08-07-connecting-issues-and-multi-select-field-support/)

## Decision

Work item flows and tracker mechanics will live in different plugins. `zantarix` skills will own every flow that acts on the project's own work items, and will hold no knowledge of any particular tracker. Each tracker plugin will hold its tracker's mechanics in one skill, `<tracker>:work-items`.

A skill that files work items into one fixed repository, as `memory-reconciliation` reports to this marketplace on GitHub, is not a flow on the project's own tracker and is outside this decision.

### One reference skill per tracker

A flow will reach a tracker only by loading that tracker's `work-items` skill and following the operation it needs. Every such skill will answer to the same fixed set of operation names, which the contract lists, so a flow names an operation once and each tracker plugin supplies it. Where an operation carries a value that trackers name differently, as a work item's stage does, the contract names it once, and each tracker maps the contract's name to its own value. An operation a tracker cannot perform will be listed and stated as missing. The skill will be reference material for the model, hidden from the user's `/` menu, and may split its operations into supporting files behind an index. [Work Item Tracker Contract](work-item-tracker-contract.md) carries the contract in full.

What a merged change does to a work item it names is the tracker's to say. A commit or a change request will take its closing text, and any mention of the work item, from the tracker's skill, given the forge that will merge the change.

Any plugin may implement the contract, including one published outside this marketplace — a JIRA plugin, for example — and the flows will work with it unchanged.

### Which tracker

Dispatch needs to know which tracker's `work-items` skill to load, and the tracker need not be the forge. A `zantarix` rule will therefore resolve which tracker holds a work item before a flow dispatches to it, under the resolution order in the contract. The forge's `origin` remote will supply only the owner and repository of a tracker already resolved, and only where that tracker shares the remote's host.

A tracker the project states will be honoured or refused. Where no `work-items` skill serves it, its work item operations will be refused and the missing plugin named, rather than routed to another tracker's skill or to the tracker's own tools.

### Judgment stays in rules

Content that corrects judgment about work items — record a relationship as a native link, record pre-work as child work items, move status with the stage of work — will stay in always-loaded rules, as [ADR-0008](0008-keep-judgment-correcting-content-out-of-on-demand-skills.md) requires. Where that judgment holds for every tracker, the rule will be a `zantarix` rule and will name the operation it needs rather than any tracker's tools. Where the judgment is one tracker's own, such as how GitLab's `#`, `!`, and `&` references differ, the rule will stay in that tracker's plugin. Mechanics will move out of rules and into the tracker's `work-items` skill, which cites the `zantarix` rules for any judgment it needs, so each tracker plugin will depend on `zantarix`. That move is the one ADR-0008 permits: the trigger that loads the skill is checkable, since an always-loaded rule sends every work item operation to it, and the skill's index sends each operation to its own material.

## Consequences

### Positive

- Tracker knowledge is written once per tracker. A change to how a tracker creates or links work items is made in its `work-items` skill and reaches every flow.
- A new tracker needs one plugin that implements the contract, and no flow changes.
- Each user-facing flow has one name in the `/` menu, because the tracker skills are hidden and named differently from every flow.
- A project whose tracker differs from its forge reaches the right tracker wherever the reference form or a project statement names it, because resolution never takes the tracker from the forge's remote.
- The link and child work item rules reach GitHub projects as well as GitLab ones.
- Commit and request text closes a work item only where its tracker will act on it, and names a work item only in a form its tracker will not mistake for a closing instruction.

### Negative

- A flow now spans two plugins. Its behaviour on a tracker depends on that tracker's `work-items` skill, and a flow change that needs a new operation must be made in every tracker plugin before it works everywhere.
- The operation names are a contract between plugins with nothing mechanical to check it. A tracker skill that drifts from it fails only when a flow asks for the operation it lacks.
- An operation's mechanics are on demand, so a flow pays a skill load, and often a supporting file read, for each tracker operation it performs.
- `github` and `gitlab` are forge plugins and tracker plugins at once, so enabling one for its forge also makes it a tracker candidate. A project whose tracker differs from its forge must state its tracker, or a bare reference resolves to the forge plugin's `work-items` skill without asking.
- Recognising a reference form is part of resolution and sits in the `zantarix` rule, so a tracker whose references take a new form needs a change in `zantarix` before a reference in that form resolves to it.
- `github` and `gitlab` can no longer be installed without `zantarix`. A project that wants only a forge's change request skills takes on the whole `zantarix` plugin, its always-loaded rules included.
- A project whose tracker has no plugin gets a refusal where it could have had a best-effort command, until someone writes the plugin.
- Moving the mechanics into one skill retires the `gitlab` skills that held them, so any habit or external text that invoked those skills by name must change.

### Neutral

- Tracker resolution adds a step before any flow can act, and it asks the user where the project states no tracker and more than one tracker plugin is enabled. Flows that call one another each resolve, so that question can be asked more than once in one chain.
- A tracker that tells fewer stages apart than the contract names maps several stages to one value, so a stage move there can change nothing a person sees. GitHub issues are open through every stage before `done`.

## Alternatives Considered

### Branch per tracker inside each flow skill

Each `zantarix` flow skill carries a self-contained section for every tracker it supports — `gh` commands beside the GitLab work-item tools — which is the shape of the two flows brought in from another project. Rejected because it duplicates tracker knowledge into every flow that touches a work item: a change to how a tracker links or creates work items must then be found and repeated in each of them, and a new tracker means editing every flow.

### Give the flow skill and each tracker's skill the same name

Publish `zantarix:create-work-item` beside `gitlab:create-work-item` and `github:create-work-item`, with the flow delegating to whichever tracker skill applies. Rejected because skills from different plugins share the `/` menu: typing `/create` offers several equal matches whose order this project does not control, and tab completion needs one unique match to complete.

### One skill per operation per tracker

Give each operation its own skill in each tracker plugin, such as `gitlab:fetch-work-item` and `gitlab:link-work-items`. Rejected because the `zantarix` text must then name several skills for each tracker, which brings the per-tracker branching back into the flows by another route.

### Resolve the tracker from the active plugin and the remote

Keep the way the flows choose a platform today: the active plugin, then the `origin` remote. Rejected because both name the forge and both come first, so a project whose work items live in a different system from its code is sent to the wrong tracker with no way to say otherwise. The chosen order keeps plugin presence only as a fallback after the reference and the project's own statement.

### One large reference skill in a single file

Put every operation's mechanics for a tracker in one `SKILL.md`. Rejected because loading the skill for one operation would load the mechanics of every operation, most of them irrelevant to the task. An index `SKILL.md` that points to one supporting file per operation keeps the load to what the operation needs, and the contract leaves that split to each tracker plugin.
