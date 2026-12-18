# Link GitLab work items

`linkType` is uppercase: `BLOCKS`, `BLOCKED_BY`, or `RELATED`. The direction starts at the source. `BLOCKED_BY` on source #16 means "#16 is blocked by the target".

1. Get the numeric ID of each work item with `mcp__gitlab__browse_work_items` (action `get`, with `namespace` and `iid`).
2. Add the link:

```text
mcp__gitlab__manage_work_item
  action: add_link
  id: "<numeric ID of the source>"
  targetId: "<numeric ID of the target>"
  linkType: BLOCKED_BY
```

To remove a link, use `action: remove_link` with the same `id` and `targetId`.

- `id` and `targetId` take numeric IDs, not iids.
- The API cannot change the type of a link. To change the type or direction, remove the link and add it again.
- Parent and child are not links. Set `parentId` with [update.md](update.md).
- GitLab has no duplicate link type. To mark a duplicate, do these steps in order:
  1. Add a `RELATED` link from the duplicate to the original.
  2. Comment on the duplicate with [comments.md](comments.md). Name the original ("Closed as a duplicate of #N") and say where any moved content went. A `RELATED` link does not show which item is the original, so this comment is the record.
  3. Set the status `Duplicate` with [status.md](status.md). GitLab closes the work item.
