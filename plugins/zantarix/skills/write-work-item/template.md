# Work item template

This is the shared template for a new or rescoped work item. Change it by pull
request so every project uses the same version.

## Title

A short imperative phrase that names the outcome, not the activity. For
example, "Show booking cancellation reasons to site admins", not "Look into
cancellations".

## Description

Use these sections in this order. Omit a section only when the template says it
is optional. Write "None" in a required section that has no content.

```markdown
## Problem

What is wrong or missing today, who it affects, and why it matters now.

## Current behaviour

What the system does today, verified against the code. Reference code by
repository path. Optional for a work item that adds something new.

## Desired outcome

What is true when this work item is done, from the user's point of view.

## Scope

**In scope**

- ...

**Out of scope**

- ...

## Acceptance criteria

- A testable statement of done.
- ...

## Constraints and dependencies

Relevant ADRs, constraints and risks. Record dependencies on other work items
as native links, not here. Explain a dependency here only when the link alone
does not say why it exists.

## Open questions

Questions still unresolved, each with an owner if known. Optional.

## Links

Only links the tracker cannot record natively. Optional. Work item
relationships go in the tracker's link fields, not here.

---
🤖 Submitted by Claude Code on behalf of this user.
```

## Fields

Set only the fields the tracker has. Use values that already exist.

| Field | Guidance |
| ----- | -------- |
| Type | Issue, task, bug or the tracker's equivalent. |
| Labels | Existing labels only. Area or component labels for the code the work touches. |
| Priority | As agreed with the user. Do not guess. |
| Estimate | As agreed with the user. Leave empty if not agreed. |
| Parent | The epic or parent work item, if any. Set the parent field, not a link. |
| Links | Native links to related work items (blocks, is blocked by, relates to, duplicates). |
