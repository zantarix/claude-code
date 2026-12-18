---
name: get-work-item-context
description: Fetch a work item from any tracker with its comments, current fields and linked items, and report the context back to the caller. Read-only. Invoke it whenever a workflow needs the full context of a work item.
---

Fetch the full context of the work item that $ARGUMENTS references (e.g. `#14`, `org/repo#14`, or a full work item URL). If no reference is provided, ask the user for one before proceeding.

This skill is read-only. Do not change the work item's status, assignee, labels or any other field. Do not read the local codebase: this skill collects remote context only (work item data, git remotes, and tracker CLI or MCP calls).

## Step 1: Find the tracker

Find the tracker per the `hosting` rule, and load its `<tracker>:work-items` skill.

## Step 2: Fetch the work item

Use the `fetch` operation of the tracker skill. Fetch the **referenced work item** with its **comments**, its **status**, and every **linked or related item**: parent, children, typed links, and duplicates. Also fetch the title and description of each linked item, and of any work item that the description or comments reference. Read everything. Callers rely on this context for all later decisions.

## Step 3: Report back

Report the context back to whatever invoked this skill (another skill's workflow or the user directly) in this shape:

- **Reference and tracker**: the canonical reference, URL, and tracker.
- **Title and description**: verbatim. Say if the description holds inline media (images, attachments).
- **Fields**: type, status, labels, assignee, milestone, iteration, parent — whichever the tracker has, with their current values.
- **Comments**: a summary in order, quoting any that change scope or record a decision.
- **Linked items**: the native links only — parent, children, and typed links such as blocks, relates to, or duplicate of. Give the reference, link type and direction, title, status, and a one-line summary of each.
- **Prose references**: work items or URLs that the description or comments mention but that are not native links.
- **Signals**: anything a caller should act on — for example comments that contradict the description, or a description that is empty or stale.
