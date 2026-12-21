---
name: write-work-item
description: |-
  Shared back half of `create-work-item` and `rescope-work-item`: draft a work
  item to the shared template, get the user's approval, and write it to the
  tracker as a new work item or as a rewrite of an existing one. Invoke it only
  from those skills, after their deep-dive reaches a shared understanding.
user-invocable: false
---

Draft, confirm, and write a work item. $ARGUMENTS holds the existing work item reference for a rewrite, or nothing for a new work item.

Before you start, the conversation must hold:

- the shared understanding that the caller's `zantarix:deep-dive` reported
- the caller's codebase findings
- for a rewrite, the `zantarix:get-work-item-context` report of the existing work item

If any of these is missing, stop and tell the caller what is missing. Do not create a substitute.

Find the tracker per the `hosting` rule, and load its `<tracker>:work-items` skill. Every tracker call below uses an operation of that skill.

## Step 1: Draft

Read [template.md](template.md) and follow it exactly. Do not add, drop, or rename its sections.

- Write the description from the shared understanding. For a rewrite, do not copy the old description.
- For labels and fields, use only values that already exist on the tracker. If a new label seems necessary, propose it to the user. Do not create it without approval.
- Record every relationship to another work item as a native link, per the `work-item-links` rule. Put the parent in the parent field, not in a link.
- For a rewrite, turn each prose reference from the context report into a native link, or drop it if the deep-dive found it irrelevant. Remove an existing link only if the user agreed to it during the deep-dive.
- Set or change the stage, assignee, milestone, or iteration only if the user agreed to it during the deep-dive.
- If the deep-dive agreed to split the work, list each part as a proposed child work item, per the `child-work-items` rule.

Write the draft to a file in the scratchpad directory.

## Step 2: Confirm with the user

The write changes shared, outward-facing content. This step also confirms the shared understanding: the deep-dive skipped its own summary. Show the user:

- the proposed title and description in full
- every field and label you will set. For a rewrite, show a before/after table of every field and label you will change.
- every link you will add or remove, with its type and direction
- each proposed child work item, with its title
- for a rewrite, any inline media or rich content in the old description that the rewrite will drop

Ask for explicit approval. Invite the user to raise anything that the deep-dive did not address.

- If the user raises a new point that needs a decision, settle it with them one question at a time, as `zantarix:deep-dive` does.
- Apply each correction or decision as an edit to the draft file. Do not write the draft again from the start.
- Show the updated draft again. Repeat until the user approves it.

If they decline, stop without writing anything.

## Step 3: Write

1. For a new work item, use the `create` operation. For a rewrite, use the `update` operation. Write the description as markdown so the tracker renders headings and lists. For a custom type or a type change, use the `types` operation.
2. Add and remove the approved links with the `links` operation. Skip a link that already exists. If the tracker cannot remove a link, list it in the report for the user to remove by hand.
3. Create each approved child work item with the `create` operation.
4. Set the approved stage with the `status` operation.
5. For a rewrite, add a comment with the `comments` operation. Say that the work item was rescoped, and summarise what changed and why. End it with the attribution footer from the `agent-role` rule. The tracker's history keeps the old description.

## Step 4: Report

Give the user the URL of the work item and of each child work item, and a short summary. If they want to start the work, suggest `/zantarix:implement-work-item`. Do not start it yourself.
