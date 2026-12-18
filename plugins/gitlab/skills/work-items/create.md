# Create a GitLab work item

`mcp__gitlab__manage_work_item` creates only the built-in types in its `workItemType` enum (`ISSUE`, `TASK`, `EPIC`, `INCIDENT`, and others). To create a `Bug`, `Ticket`, or `Tracker`, follow [types.md](types.md).

```text
mcp__gitlab__manage_work_item
  action: create
  namespace: group/project   # a GROUP path for EPIC, a PROJECT path for ISSUE and TASK
  workItemType: ISSUE
  title: "Show cancellation reasons to site admins"
  description: "<markdown>"
  labelIds: ["<label ID>", ...]
  parentId: "<numeric ID of the parent>"   # optional
```

- `labelIds`, `assigneeIds`, and `milestoneId` take IDs, not names. Get label IDs with `mcp__gitlab__browse_labels`.
- A child work item is a create with `parentId`. Choose the child type from the parent type: a child of an `Issue` is a `TASK`, and a child of an `Epic` is an `ISSUE` or an `EPIC`. A `Task` must have a project namespace. Do not mention the parent in the description. The hierarchy widget records the relationship.
- `parentId` takes the numeric ID or the GID. It does not take the iid.
- Record the returned iid and URL. Then add links with [links.md](links.md) and set the status with [status.md](status.md).
