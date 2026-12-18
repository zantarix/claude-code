# Update a GitLab work item

Use `mcp__gitlab__manage_work_item` (action `update`, with `id` set to the numeric ID).

- **Description.** Send `description` to replace all of it. To change only part of it, send `description_edits` with exact `old_text` and `new_text` pairs. Use `dry_run: true` first to see the diff. GitLab has no atomic check, so a change saved by someone else between your read and your write is lost.
- **Labels.** `labelIds` replaces all labels. `addLabelIds` and `removeLabelIds` change only the labels that you name. Do not use `labelIds` together with the other two. All three take label IDs from `mcp__gitlab__browse_labels`.
- **Other fields.** `title`, `assigneeIds`, `milestoneId`, `iterationId`, `weight`, `dueDate`, `startDate`, and `parentId`. A field that you leave out does not change.
- **State.** `state: CLOSE` or `REOPEN` changes the state. To set a status value, follow [status.md](status.md).
- **Type.** The `update` action cannot change the type. Follow [types.md](types.md).
