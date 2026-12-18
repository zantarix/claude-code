# GitLab work item status

Status is a native field, not a label. The values are `Triage` → `To do` → `In progress` → `Done`. `Blocked` is a side state of `In progress`. `Duplicate` and `Won't do` are terminal values. The `work-item-stages` rule says when to change the stage.

Callers name a stage of the work item tracker contract. Map it to the GitLab value:

| Stage | GitLab value |
| ----- | ------------ |
| `triage` | `Triage` |
| `ready` | `To do` |
| `started` | `In progress` |
| `blocked` | `Blocked` |
| `done` | `Done` |
| `duplicate` | `Duplicate`. Follow the duplicate steps in [links.md](links.md). They set this value. |
| `wont-do` | `Won't do` |

## Read the status

The MCP cannot read the status. Use `glab api graphql` with the GID (`gid://gitlab/WorkItem/<numeric ID>`). This query works for project and group work items, including Epics:

```sh
glab api graphql -f query='query { workItem(id: "GID") { state widgets { ... on WorkItemWidgetStatus { status { name } } } } }'
```

Before you set a status, read the current status. If it is at a later stage than the target, stop, per the `work-item-stages` rule.

## Set `Done`

Close the work item with `mcp__gitlab__manage_work_item` (action `update`, `id` set to the numeric ID, `state: CLOSE`). GitLab sets the status to `Done`.

## Set another value

The MCP cannot set other values. Use `glab api graphql`:

```sh
# 1. Look up the status IDs (once for each session)
glab api graphql -f query='query { workItemAllowedStatuses { nodes { id name } } }'

# 2. Set the status (replace GID and STATUS_GID)
glab api graphql -f query='mutation { workItemUpdate(input: { id: "GID", statusWidget: { status: "STATUS_GID" } }) { errors workItem { state } } }'
```

Setting `Duplicate` closes the work item. After you set `Won't do`, read `workItem.state` in the response. If it is still `OPEN`, close the work item with the `Set Done` call, then read the status again. If the close changed it to `Done`, set `Won't do` again with the mutation above.
