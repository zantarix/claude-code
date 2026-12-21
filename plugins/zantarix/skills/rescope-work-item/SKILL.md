---
name: rescope-work-item
description: Rescope an existing work item on any tracker — gather its context and the relevant code, explore the problem space with the user via deep-dive, then rewrite its description, labels, and fields to the shared work item template through `write-work-item`. Proactively use this skill when the user wants to refine, groom, clarify or rescope a work item, or when you find that a work item the user is discussing is vague, stale or contradicts the code. Inside zantarix:implement-work-item, do not start it: suggest it to the user instead.
---

Rescope the work item that $ARGUMENTS references (e.g. `#14`, `org/repo#14`, or a full work item URL). If no reference is provided, ask the user for one before proceeding.

The result is a rewritten work item, not an implementation plan. Do not plan or implement the work in this skill.

## Step 1: Get the work item context

Invoke the `zantarix:get-work-item-context` skill via the Skill tool with the reference. Keep its report: `write-work-item` compares the current fields against the proposed ones.

## Step 2: Investigate the codebase

Build an independent view of the problem from the code. Do not trust the work item's claims about the code; verify them.

- Read any `CONTEXT.md` or `CONTEXT-MAP.md` file in this repo, and use its terms.
- Read the ADRs or architecture bundle per the `adr` rule, and note any decision that constrains this work item.
- Find the code, tests and configuration the work item touches. For a broad search, delegate to an `Explore` agent.
- Record what you find: current behaviour, where it lives (`file:line`), whether the described problem still exists, related work already done, and anything the work item gets wrong or leaves out.

## Step 3: Explore the problem space with the user

Invoke the `zantarix:deep-dive` skill via the Skill tool. Pass the work item context and your codebase findings, and ask it to reach a shared understanding of:

- the problem and who it affects;
- the desired outcome;
- what is in scope and what is explicitly out of scope;
- testable acceptance criteria;
- constraints, dependencies and risks;
- relationships to other work items: parent, blocks, blocked by, relates to, duplicates;
- whether the work item should be split, and how;
- the labels and fields the work item should carry.

Tell `zantarix:deep-dive` to skip its closing summary. The draft in `zantarix:write-work-item` confirms the understanding with the user.

Wait for `zantarix:deep-dive` to report back the shared understanding before continuing.

## Step 4: Write the work item

Invoke the `zantarix:write-work-item` skill via the Skill tool with the reference. It drafts the rewrite to the shared template, gets the user's approval, writes it to the tracker, and reports back.
