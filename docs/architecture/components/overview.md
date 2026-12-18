---
type: Overview
title: Components
description: The kinds of thing a Zantarix plugin ships — skills, agents, rules, hooks, and workflows — what each is good for, how they reach a consumer project, and what each costs in context.
tags: [components, plugins, skills, rules, agents, hooks, workflows, distribution]
generated: { by: architecture-curator/claude-opus-5-5, at: 2026-12-18T11:58:55Z }
status: stable
---

# Components

This marketplace publishes six plugins — `zantarix`, `github`, `gitlab`,
`rescript`, `rust`, and `rules`, the rules loader the other five depend on — built
from five kinds of component. Choosing between them is
the most common design question here, and the axis that decides it is **when the
content needs to be in context**.

Today the corpus is 35 skills, 5 agents, 49 rules, a hooks module in every
plugin, command hooks in two, and one workflow.

## The five kinds

### Rules — always loaded, so always paying

A rule is markdown directives at `plugins/<plugin>/rules/<name>.md`, injected into context
whenever it is in scope. That makes a rule the right home for something that must
shape behaviour without anyone deciding to consult it, and the wrong home for
anything long: rules are capped at 50 lines, and one that outgrows the cap is
split by concern rather than trimmed.

Because a rule is always paying, scope is the main lever. A `paths:` frontmatter
list of globs restricts it to matching files; 21 of the 49 rules are scoped this
way, and only genuinely universal concerns — style, security, workflow — are left
repo-wide. Rules are directives, not explanations: rationale is folded into the
instruction where it changes how the rule applies, and dropped where it does not.

### Skills — loaded on demand, so they can be long

A skill is a procedure at `plugins/<name>/skills/<skill>/SKILL.md`, loaded only
when invoked. That inverts the rule's economics: a skill can carry a long recipe,
a worked example, or a shell incantation, because nobody pays for it until they
need it.

Skills may ship files beside them — `review` bundles a materialisation script —
and those are addressed through `${CLAUDE_SKILL_DIR}`.

`disable-model-invocation: true` removes a skill from the model's reach while
leaving it available to the user. It carries three distinct meanings here,
described in the [orchestration overview](../orchestration/overview.md): a human
authorisation gate, a procedure that only makes sense once the human has done
something out of band, or reference prose nobody invokes at all, kept off every
agent's skill listing because it is there to be preloaded.

`user-invocable: false` restricts the opposite caller: it hides a skill from the
user's `/` menu while leaving it to the model. It is for reference material the
model loads as part of another skill's work, and that a user has no reason to run
as a command.

The common failure is writing as a skill what a rule should carry. A skill that
must fire *reliably* on some trigger is only as reliable as the model's decision to
invoke it, so the pattern in use is a short scoped rule that names the trigger and
delegates to the skill for the procedure — the rule pays a few lines always, the
skill's bulk is paid on use.

### Agents — a separate context with its own remit

An agent at `plugins/<name>/agents/<name>.md` is a system prompt for a subagent
with its own context window and tool grants. Agents are for work that wants
isolation, a narrower toolset, or a voice of its own — the four `-reviewer` agents
and the architecture curator.

An agent's frontmatter can **preload** skills, and three agents do. Preloading is
worth understanding precisely: a preloaded skill costs exactly what prompt text
costs, because it is in context from the first turn. It buys shared authorship —
one wording used by several agents — not context. Only skills that fire
*sometimes* save anything by being left on demand.

That framing has a limit. **Content that exists to correct in-the-moment
judgment is not gated behind in-the-moment judgment**
([ADR-0008](0008-keep-judgment-correcting-content-out-of-on-demand-skills.md)):
a fixed authoring order or a checklist against a predictable failure stays
loaded however large it grows, and only material fired by something the agent can
check rather than recognise may be left on demand.

The curator is where this bites. Roughly two thirds of its prompt is ADR-authoring
and errata apparatus that does not fire when it edits a specification or an
overview — which under the regime is the common case — so the saving from
splitting it is real, and the prompt stays whole anyway.

### Hooks — the only mechanical enforcement

Hooks come in two forms, both registered in the plugin's `hooks/hooks.json`; no
plugin registers hooks in `plugin.json`. A **command hook** is a script listed
under that file's `hooks` key for `PreToolUse` or `PostToolUse`, receiving the
tool payload as JSON on stdin. A **hooks module** is a TypeScript module the same
file names under `modules`, written against Claude Code's early-access function-hooks API: it hooks engine
events directly and reaches everything else through the engine interface, with no
filesystem or Node access of its own. Hooks are the only component that can *stop*
something: prompt text is advisory, and a sufficiently distracted model will talk
itself past it.

Two plugins ship command hooks. `zantarix` guards the architecture bundle's
authorship and formats markdown after every edit; `rust` carries its own
formatter. A `PreToolUse` hook denies by returning a structured decision with a
reason the model can act on, which is why the guard's denial names both routes to
compliance rather than just refusing.

Every plugin ships a hooks module, and today all of them serve rule loading,
described below: the `rules` plugin's module is the loader, and each other
plugin's module only registers that plugin's rules with it. None of them gates
anything.

### Workflows — scripts the Workflow tool runs by name

A workflow is a script in a plugin-root `workflows/` directory, run by the
Workflow tool and addressed by name as `<plugin>:<name>` rather than by path — the
tool refuses a script path outside the working directory, so a path into a
plugin's install directory cannot reach it. `zantarix` ships one,
`review-fanout`, which the `review` skill drives.

The harness also exposes every plugin workflow as a user-invocable
`/<plugin>:<name>` command, and there is no `disable-model-invocation`
equivalent to withhold it. A workflow meant only as a skill's engine therefore
guards itself: `review-fanout` throws unless it receives a mode argument that
only its skill supplies.

## Work items and change requests: flows and hosting mechanics

A **tracker** holds a project's work items and a **forge** hosts its code, and one
project can use a different system for each. Work item handling is split along
that line, as
[ADR-0011](0011-dispatch-work-item-operations-through-a-per-tracker-skill.md)
decides. `zantarix` holds the flows — `get-work-item-context`,
`implement-work-item`, `rescope-work-item`, `create-work-item`, and the hidden
`write-work-item` that the last two end in — and each tracker plugin holds its
tracker's mechanics in one hidden reference skill, `<tracker>:work-items`, that
answers the operations the flows name. `gitlab` splits its operations across one
file each behind an index, and `github` keeps them in a single file.
[Work Item Tracker Contract](work-item-tracker-contract.md) carries the contract
between the two sides.

The judgment rules sit on the same line. `hosting`, `work-item-links`,
`child-work-items`, `work-item-stages`, and `work-item-auto-close` are `zantarix`
rules that hold for every tracker, and `gitlab` keeps the rules whose judgment is GitLab's own, such as its
reference sigils. `hosting` finds both the tracker and the forge, reading first a
project's own statement in `.claude/rules/project-hosting.md`, which
`/zantarix:init` writes. This repository's file names GitHub as both.

Because each tracker skill cites those rules, `github` and `gitlab` list `zantarix`
under `dependencies` beside `rules`, so installing either installs `zantarix` too.
The commit and request-opening skills take any closing text from the tracker's
`auto-close` operation rather than writing their own.

Forges follow the same pattern for change requests, as
[ADR-0012](0012-dispatch-change-request-operations-through-a-per-forge-skill.md)
decides. Each forge plugin holds one hidden reference skill,
`<forge>:change-requests`, with three operations: `open`, which hands over to the
forge's user-facing request skill — `github:create-pull-request` or
`gitlab:create-merge-request` — `review-comments`, and `post-review`. `upstream`
opens a change request through `open` and names no forge, and both request skills
post a session review through `post-review`: GitHub as one inline review, GitLab
as one batched draft-note review. [Change Request Contract](change-request-contract.md)
carries that contract. Any other request to a forge follows the forge plugin's
own rules.

A skill can draw on both kinds at once. `upstream`, for one, resolves the forge
for its change request while the commit it makes takes closing text from the
tracker.

ADR-0011 and ADR-0012 are Accepted and built: flows reach a tracker only through
its `work-items` skill and a forge's change requests only through its
`change-requests` skill. The `github` and `gitlab` skills and rules that held
these mechanics before are gone.

## How any of it reaches a consumer

Plugins are pulled in through `extraKnownMarketplaces` in a consumer's
`.claude/settings.json`, and skills, agents, hooks, workflows, and rules arrive with
them.

Rules arrive by a route of the plugins' own, because the plugin harness still has
no rules component — the gap is tracked upstream at
[anthropics/claude-code#14200](https://github.com/anthropics/claude-code/issues/14200).
Each plugin keeps its rules in its own `rules/` directory, and they reach a session
through hooks modules, as [ADR-0009](0009-distribute-rules-through-plugin-hooks-modules.md)
decides. The loading itself is done by one plugin, `rules`, as
[ADR-0010](0010-load-every-plugins-rules-through-a-shared-rules-plugin.md) decides:
the other five list it under `dependencies` in their `plugin.json`, so installing
any of them installs it, and each registers its own name and directory with it at
session start. [Plugin Rule Loading](rule-loading.md) carries the loader's
contract. Both decisions are built; both are still Proposed.

Rules therefore depend on hooks modules loading at all. The API is early access,
and whether a module loads depends on a switch in Claude Code rather than on
anything the plugin ships: with it off, no rule loads and the conversation shows
nothing. A `/zantarix-rules` command lists each registered plugin's rules, which is the way to
tell.

Because every rules-shipping plugin depends on `rules`, disabling or uninstalling
`rules` disables those plugins too, not only their rules. The dependencies carry no
version constraint, so each tracks the latest `rules` the marketplace publishes.

The route ADR-0009 replaced had consumers add this repository as a git submodule
and symlink `rules/<plugin>/` directories into their own `.claude/rules/`. A
consumer still set up that way receives each rule twice, and the loader warns at
session start, naming the plugin, when it finds a registered plugin's rules
duplicated there.

This repository has left the old route: its own `.claude/rules/` holds only the
project override `changesets.md`. It enables `zantarix`, `github`, and `gitlab`
from the installed — that is, pushed — plugin versions, so its sessions receive
organisation rules only through whatever loader those versions carry.

A consumer distinguishes organisation rules from its own by origin: a rule a
plugin delivered is org-level and immutable locally, while a file in `.claude/rules/`
is the project's own and may override — with contradictions surfaced rather than
blended.

## Consequences worth knowing before adding something

- **The repository has no build or compile step, and little is tested.** The
  rules loader's pure parsing and matching logic has unit tests, run with
  `claude plugin test plugins/rules`; the engine-facing half of the loader and
  every other component —
  configuration and markdown — are validated only by reading. The
  `plugin-reviewer` agent exists for this, and it is the check that catches
  contradiction-at-a-distance between a prompt and the rules around it.
- **Distributed prompts are self-contained.** This bundle is not distributed, so a
  consumer project's agent never reads it. These documents explain *why* the
  prompts say what they say; the operative instruction always lives in the prompt.
- **Component names share one namespace per kind.** Two plugins both publish a
  `code-reviewer`, which discovery-by-suffix surfaces as two agents with matching
  bare names in a repository enabling both.
