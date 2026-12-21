---
name: create-work-item
description: Create a new work item on any tracker — check the request against the relevant code, explore the problem space with the user via deep-dive, then write the work item to the shared work item template through `write-work-item`. Use when the user asks to create, file, open, or raise a work item, issue, or ticket.
---

Create a work item for the work that $ARGUMENTS describes. If nothing is described, ask the user what the work item is for before proceeding.

The result is a new work item, not an implementation plan. Do not plan or implement the work in this skill. To change an existing work item, use `zantarix:rescope-work-item` instead.

## Step 1: Find the tracker

Find the tracker per the `hosting` rule. If the description references an existing work item for the same work, stop and suggest `/zantarix:rescope-work-item` for it.

## Step 2: Investigate the codebase

Build an independent view of the problem from the code. Do not trust the request's claims about the code. Verify them.

- Read any `CONTEXT.md` or `CONTEXT-MAP.md` file in this repo, and use its terms.
- Read the ADRs or architecture bundle per the `adr` rule. Note any decision that constrains this work.
- Find the code, tests, and configuration that the work touches. For a broad search, delegate to an `Explore` agent.
- Record what you find:
  - the current behaviour and where it lives (`file:line`)
  - whether the described problem exists
  - related work that is already done
  - anything that the request gets wrong or leaves out

## Step 3: Explore the problem space with the user

Invoke the `zantarix:deep-dive` skill via the Skill tool. Pass the request and your codebase findings. Ask it to reach a shared understanding of:

- the problem and who it affects
- the desired outcome
- what is in scope and what is explicitly out of scope
- testable acceptance criteria
- constraints, dependencies, and risks
- relationships to other work items: parent, blocks, blocked by, relates to, and duplicates
- whether the work should be split, and how
- the type, labels, and fields that the work item should carry

Tell `zantarix:deep-dive` to skip its closing summary. The draft in `zantarix:write-work-item` confirms the understanding with the user.

Wait for `zantarix:deep-dive` to report back the shared understanding before you continue.

## Step 4: Write the work item

Invoke the `zantarix:write-work-item` skill via the Skill tool with no arguments. It drafts the work item to the shared template, gets the user's approval, creates it on the tracker, and reports back.
