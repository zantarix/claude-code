# GitLab work item types

The `workItemType` enum of `mcp__gitlab__manage_work_item` accepts only built-in types. Custom types and type changes need `glab api graphql`.

## Type GIDs

Known GIDs for the `zantarix` top-level group (valid across all projects):

- `Bug` → `gid://gitlab/WorkItems::Type/1114`
- `Epic` → `gid://gitlab/WorkItems::Type/8`
- `Incident` → `gid://gitlab/WorkItems::Type/2`
- `Issue` → `gid://gitlab/WorkItems::Type/1`
- `Task` → `gid://gitlab/WorkItems::Type/5`
- `Ticket` → `gid://gitlab/WorkItems::Type/9`
- `Tracker` → `gid://gitlab/WorkItems::Type/1100`

For another namespace, list its types with `mcp__gitlab__browse_work_items` (action `list_types`), or with:

```sh
glab api graphql -f query='query { namespace(fullPath: "NAMESPACE_PATH") { workItemTypes { nodes { id name } } } }'
```

## Create a work item of a custom type

```sh
glab api graphql -f query='mutation { workItemCreate(input: {
  namespacePath: "NAMESPACE",
  workItemTypeId: "gid://gitlab/WorkItems::Type/1114",
  title: "Title here"
}) { errors workItem { id iid webUrl workItemType { name } } } }'
```

After the create, use the MCP for all other changes. See [update.md](update.md), [links.md](links.md), and [comments.md](comments.md).

## Change the type of a work item

Use `workItemConvert`, not `workItemUpdate`. `WorkItemUpdateInput` does not accept `workItemTypeId`.

```sh
glab api graphql -f query='mutation { workItemConvert(input: {
  id: "gid://gitlab/WorkItem/NUMERIC_ID",
  workItemTypeId: "gid://gitlab/WorkItems::Type/1114"
}) { errors workItem { workItemType { name } } } }'
```

GitLab refuses some conversions. Read `errors` and report the refusal to the user. Known refusals:

- A work item with a parent cannot become a `Bug`. Ask the user whether to remove the parent or keep the type.
- A conversion to `Ticket` from an `Incident` failed with "Work items cannot be converted to Ticket".
