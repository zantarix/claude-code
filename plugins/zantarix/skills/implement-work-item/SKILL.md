---
name: implement-work-item
description: Take a work item reference to completion — fetch the work item, clarify intent with the user, then plan or implement via plan mode or /plan-adr.
---

Implement the work item that $ARGUMENTS references (e.g. `#14`, `org/repo#14`, or a full work item URL). If no reference is provided, ask the user for one before proceeding.

**No local codebase reads are permitted before Step 4.** Steps 1–3 are exclusively remote context (work item data, git remotes, and tracker CLI or MCP calls). Do not read source files, schemas, configs, or local ADR files at any point before calling `EnterPlanMode`.

## Step 1: Get the work item context

Invoke the `zantarix:get-work-item-context` skill via the Skill tool with the reference. Read its full report before forming a plan — the work item content shapes all subsequent decisions.

## Step 2: Mark the work item as started

Set the work item to the `started` stage with the `status` operation of the tracker's `<tracker>:work-items` skill. Follow the `work-item-stages` rule. If the tracker cannot represent `started`, skip this step. If you updated the status, then also assign the work item to the user with the `update` operation.

## Step 3: Clarify with the user

Before planning, surface anything that needs the user's input based on the work item content alone:

- Ask about scope or priority if the work item is ambiguous.
- Flag conflicts between the work item and decisions that are visible from the work item description (referenced ADRs, stated constraints).

Keep questions focused; don't ask about things you can resolve by reading the work item or project context.

If the work item is vague, stale, or contradicts itself, suggest `/zantarix:rescope-work-item` to the user. Do not start it yourself.

## Step 4: Enter plan mode

Call `EnterPlanMode` directly — do **not** invoke any skill at this step. `/plan-adr` must not be used as the entry point into planning.

Once in plan mode, start by familiarising yourself with any `CONTEXT.md` or `CONTEXT-MAP.md` file that exists in this repo if you haven't already loaded them.

Inside plan mode:

1. Explore the codebase to understand scope and existing patterns.
2. Based on what you find, assess whether the work warrants `/plan-adr`: does it introduce a new architectural surface, require choosing between alternatives with meaningfully different trade-offs, or commit to a cross-cutting pattern? Apply the criteria from the `adr` rule.
   - **If yes**: invoke the `/plan-adr` skill with the work item context and exploration findings as the starting point.
   - **If no**: complete the implementation plan here and present it to the user for approval. The plan must include a note identifying the work item being implemented (e.g. "This plan implements `<reference>`") so that when a change request is created later, the work item reference is available for the `work-item-auto-close` rule.

The `/plan-adr` invocation, if warranted, comes *after* exploration — never before.

## Step 5: Follow through

Work the agreed path through to the user's stated goal. The goal may be planning only rather than full implementation — deliver what was actually asked for and stop there.
