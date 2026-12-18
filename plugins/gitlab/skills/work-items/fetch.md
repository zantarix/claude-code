# Fetch a GitLab work item

1. Get the work item with `mcp__gitlab__browse_work_items` (action `get`, with `namespace` and `iid`). The result holds the title, description, type, state, labels, assignees, milestone, iteration, parent, and linked items. Record the numeric ID. Other operations need it.
2. Get the comments with `browse_work_items` (action `list_discussions`, with `namespace` and `iid`). Follow `endCursor` until no pages remain. System notes are in the same list. Keep them separate from human comments.
3. Get the children from the `HIERARCHY` widget of the `get` result. It lists open and closed children of every type. Do not use action `list` for this. It returns only open items by default, and a group namespace returns only Epics.
4. Get the merge requests that mention the work item with `browse_work_items` (action `list_related_merge_requests`).
5. Read the native status with the query in [status.md](status.md). The `get` result does not reliably include it.
6. For the parent, each child, and each linked item, get the title, description, and state with `browse_work_items` (action `get`).
