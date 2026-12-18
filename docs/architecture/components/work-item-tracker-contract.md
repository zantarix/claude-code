---
type: Specification
title: Work Item Tracker Contract
description: The contract between the `zantarix` work item flows and the tracker plugins that serve them — the `work-items` reference skill, its eight operation names, the tracker-neutral stages its `status` operation sets, how a merged change closes a work item, how a missing operation is stated, the hosting statement, and how the tracker is resolved.
tags: [components, skills, rules, work-items, trackers, contract]
generated: { by: architecture-curator/claude-opus-5-5, at: 2026-12-18T11:58:55Z }
status: stable
sources:
  - { resource: "https://code.claude.com/docs/en/skills", id: cc-skills, title: "Extend Claude with skills" }
---

# Work Item Tracker Contract

The `zantarix` work item flows hold no knowledge of any tracker. Each tracker
plugin answers them through one reference skill, and this is the contract that
skill meets and the order by which a flow finds which tracker to ask
([ADR-0011](0011-dispatch-work-item-operations-through-a-per-tracker-skill.md)).
"Tracker" and "forge" are used as the project's `CONTEXT.md` defines them.

## The reference skill

A tracker plugin implements the contract with exactly one skill, named
`work-items`, so a flow addresses it as `<tracker>:work-items` — `gitlab:work-items`,
`github:work-items`, or the same name in a plugin published outside this
marketplace.

The skill sets `user-invocable: false`. That hides it from the user's `/` menu and
leaves it available to the model,[^cc-skills] which is the reverse of
`disable-model-invocation`: the model must be able to load it, and a user has no
reason to run it as a command. Its name differs from every `zantarix` skill, so
typing a flow's name offers one match.

Its description names the tracker it serves, and says that it holds tracker mechanics only, and that a whole
workflow on a work item belongs to the `zantarix` work item flow skills. It names
no flow skill, so adding or renaming a flow changes no tracker plugin. A request
such as "create an issue" therefore reaches the flow, which drafts and confirms
with the user, rather than the bare mechanics.

A tracker plugin lists `zantarix` under `dependencies` in its `plugin.json`. The
skill cites `zantarix` rules for every judgment it does not hold — which tracker,
which stage, how to link — and the description sends whole workflows to
`zantarix` skills, so the plugin is not usable without them.

## Operations

The skill's `SKILL.md` lists these operations by name. A flow or a rule names an
operation, never a tracker's tools.

| Operation | Covers |
|---|---|
| `fetch` | Read one work item with its fields, comments, and native links, and the title and description of the items it links to. |
| `create` | Create a work item with its title, description, type, and fields, including a child work item under a parent. |
| `update` | Change an existing work item's title, description, labels, assignees, and other fields, its parent included. |
| `types` | The work item types the tracker offers, how to create a work item of each, and how to change a work item's type. |
| `links` | Add and remove typed relationships between work items — blocks, blocked by, relates to, and duplicate of — with any side effect a link has on the tracker. Marking a duplicate is a procedure this operation owns: it records the original and closes the duplicate at the `duplicate` stage. |
| `comments` | Read and post comments on a work item, on every type of work item the tracker has. |
| `status` | Read and set a work item's stage, using the stage names below. For `duplicate` it sends the flow to the `links` duplicate procedure rather than setting the stage itself. |
| `auto-close` | Given a work item and the forge that will merge a change, answer with the closing text that closes the work item when the change merges, or "none", and with the mention rule: whether, and in what form, other text may name the work item without closing it. |

A tracker may cover more within an operation than the table names, such as the
merge requests related to a GitLab work item under `fetch`.

### Stages

The `status` operation reads and sets a **stage**, a tracker-neutral name for
where a work item stands. Flows and tracker-neutral rules use these names, never a
tracker's own values.

| Stage | Meaning |
|---|---|
| `triage` | Not yet assessed. |
| `ready` | Assessed, and not started. |
| `started` | Work is in progress. |
| `blocked` | Started, and cannot continue until something else happens. |
| `done` | Closed as completed. |
| `duplicate` | Closed as a duplicate of another work item, through the `links` duplicate procedure. |
| `wont-do` | Closed without completion, and set only on the user's direction. |

Each tracker's `status` operation maps every stage to the tracker's own value, and
states any stage it cannot represent. A tracker may map several stages to one
value. GitHub issues, for example, are open through every stage before `done`, so
setting `started` on an open issue leaves it as it was. The mapping lives in each
tracker's skill, and is not part of this contract.

Marking a duplicate has one owner. A tracker's duplicate procedure sets the
`duplicate` stage as one of its steps, so a flow that also set the stage through
`status` would run part of the procedure twice, or close the work item without
recording the original.

Judgment about when to move a work item between stages holds for every tracker,
so it sits in the `zantarix` rule `work-item-stages`, which names stages and sets
them through the `status` operation. A tracker skill maps stages and carries no
such judgment of its own: where it needs one, such as refusing a move backwards,
it cites that rule.

### Auto-close

Trackers differ in what a merged change does to a work item it names. GitHub and
GitLab close a work item only when a closing keyword precedes the reference, and
only for a change on their own forge. JIRA links a commit or a change request to any
issue key it mentions, and its automation may close the issue. A habitual `Closes #N`, or a reference in
a branch name, is therefore wrong on some trackers, so the text comes from the
tracker.

The answer has two parts:

- **Closing text**, or "none" where the work item cannot be closed from that forge
  — a GitLab epic, for example, or any work item whose tracker is not on the forge
  that merges. "None" means the work item reaches `done` after the merge through
  the `status` operation, and the user is told so.
- **The mention rule** — whether text that must not close the work item may name it
  at all, and in what form. Like the closing text, it depends on the merging
  forge. On the tracker's own instance a short reference is allowed. On another
  forge the full URL of the work item is used, because a short reference there
  links to an unrelated object of that forge's own. A tracker that acts on any
  mention allows none.

The `zantarix` rule `work-item-auto-close` makes commit and request text follow
the answer. The commit and request-opening skills write no closing text of their
own.

### A missing operation is stated

Every operation appears in the skill, including one the tracker cannot perform.
For that operation the skill says that the tracker does not support it, and what a
flow does instead. A stage the `status` operation cannot represent is stated in the
same way.

An omitted operation would be indistinguishable from one the plugin forgot, so a
flow could not tell a tracker's limit from a defect in its plugin.

## Files are not part of the contract

Where an operation's mechanics live is the tracker plugin's choice. The skill may
hold every operation in its `SKILL.md`, or make `SKILL.md` an index that points to
one supporting file per operation. When it does, the index tells the model to read
the operation's file before it acts. A flow names the operation only, so a plugin
can move between the two shapes without any flow changing.

The split exists so that one operation loads only its own mechanics. A tracker
with little to say per operation gains nothing from it.

## Hosting resolution

The `zantarix` rule `hosting` finds the tracker for a work item before a flow loads
any tracker skill. The same rule finds the forge, under the
[Change Request Contract](change-request-contract.md), and `auto-close` is given
the forge it finds.

### The hosting statement

A project states its hosting in `.claude/rules/project-hosting.md`, as two lines.
A host follows in parentheses only where it is not the public one:

```text
Forge: GitLab (gitlab.example.com)
Tracker: JIRA (example.atlassian.net)
```

A project path may follow the host where the work items live in a project of their
own, as in `Tracker: GitLab (gitlab.com/group/tracker)`.

The file is a project rule, so the session loads it at start and reading it is no
local read. Tools outside this marketplace can rely on the one path. A statement
in another project rule or in the project's `CLAUDE.md` still counts, so a project
that stated its hosting before the file existed keeps working.
`/zantarix:init` writes the file, moving any earlier statement into it, and
proposes a forge from the `origin` remote and the same system as tracker for the
user to confirm.

### Finding the tracker

Resolution stops at the first step that answers:

1. **The reference form.** A URL names its host, and a key such as `PROJECT-123`
   is a JIRA reference. A bare `#N` answers nothing, since GitHub and GitLab share
   the notation.
2. **The hosting statement.** `project-hosting.md`, another project rule, or
   `CLAUDE.md` names the tracker.
3. **One tracker plugin.** Exactly one `<tracker>:work-items` skill is available.
4. **The user.** Ask.

A named tracker maps to the `*:work-items` skill whose description names it,
never to a plugin name guessed from the tracker's name, so an external plugin
serving JIRA is found by what it says it serves.

Once the tracker is known, the rule finds the owner and repository, stopping at
the first source that gives them:

1. **The reference**, where it is a URL or names them, as `owner/repo#14` does.
2. **The hosting statement**, where it gives a project path after the host.
3. **The `origin` remote**, where its host is the tracker's host.
4. **The user.** Ask.

The remote never decides the tracker, and supplies nothing for a tracker on
another host.

### A stated host is honoured or refused

Where the project states its tracker and no `<tracker>:work-items` skill is
available for it, the work item operation is refused, and the user is told which
plugin is missing. It is never routed to another tracker's skill, nor to the
stated tracker's CLI or API directly. The
[Change Request Contract](change-request-contract.md) holds a stated forge to the
same rule.

A plugin author can therefore rely on a project that names their tracker
reaching their plugin or nothing, and a project can rely on its statement never
being silently replaced.

The rule covers the project's own work items and code. A skill that names a fixed
repository, as `memory-reconciliation` files in this marketplace on GitHub, uses
that repository as the skill says.

### Rationale

The remote names the forge, and the forge decides nothing about the tracker: a
project can host its code on GitHub and keep its work items in JIRA. For the
tracker, the reference comes first because it is the only evidence about the one
work item in hand. The statement comes before plugin detection because a project
can enable more than one tracker plugin, for example `github` for its forge and
another for its tracker.

Plugin presence comes third, and it is the weakest evidence. `github` and
`gitlab` serve as forge plugins and tracker plugins at once, so a project that
enables one only for its forge still offers its `work-items` skill as a tracker
candidate. Such a project states its tracker, or step 3 answers for it. The reference forms
that tracker step 1 recognises are written in the `zantarix` rule, so a tracker
with a new form of reference needs a change there.

[^cc-skills]: Extend Claude with skills
