---
name: work-items
description: |-
  GitLab tracker mechanics for work items: fetch, create, update, types, links,
  comments, status, and auto-close. Load it for any GitLab work item operation. It holds
  mechanics only. For a whole workflow on a work item, use the `zantarix`
  work item flow skills.
user-invocable: false
---

This skill is the GitLab implementation of the work item tracker contract. Each operation has its own file. Read the file for your operation before you act. Do not act from this index alone.

| Operation | File | Covers |
| --------- | ---- | ------ |
| `fetch` | [fetch.md](fetch.md) | A work item, its discussions, children, linked items, and related MRs |
| `create` | [create.md](create.md) | New work items of a built-in type, and child work items |
| `update` | [update.md](update.md) | Title, description, labels, assignees, milestone, iteration, weight, and parent |
| `types` | [types.md](types.md) | Custom types (`Bug`, `Ticket`, `Tracker`) and type changes |
| `links` | [links.md](links.md) | `BLOCKS`, `BLOCKED_BY`, and `RELATED` links, and duplicates |
| `comments` | [comments.md](comments.md) | Read, post, and reply to comments |
| `status` | [status.md](status.md) | Read and set the native status field |
| `auto-close` | [auto-close.md](auto-close.md) | The text that closes a work item when a change merges, and how to mention it without closing it |

## Shared facts

- "Work item" is the umbrella term for everything GitLab tracks. Each work item has a type: `Issue`, `Task`, `Epic`, `Objective`, or a custom type. `Issue` is one type. It is not the legacy REST `/issues` resource.
- Use the work-item tools `mcp__gitlab__browse_work_items` and `mcp__gitlab__manage_work_item` for all types. Use the legacy `/issues` endpoints only when the work-item tools do not expose what you need. Those endpoints miss the status, hierarchy, linked items, and custom field widgets.
- A work item has three identifiers. Do not mix them:
  - The **iid** is the number in `#N`. It is unique only in its namespace. Use it with `namespace`.
  - The **numeric ID** is unique on the instance. Most `id`, `parentId`, and `targetId` parameters need it. Get it with `browse_work_items` (action `get`, with `namespace` and `iid`).
  - The **GID** is `gid://gitlab/WorkItem/<numeric ID>`. GraphQL needs it. The MCP accepts it in place of the numeric ID.
- Epics live in a group namespace. Issues and Tasks live in a project namespace.
- Respect the sigil in a reference, per the `ref-notation` rule. `!N` is a merge request, not a work item.
- For `glab api` calls, read the `glab-api-gotchas` rule first.
