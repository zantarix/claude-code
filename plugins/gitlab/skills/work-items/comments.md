# Comment on a GitLab work item

- **Read.** Use `mcp__gitlab__browse_work_items` (action `list_discussions`, with `namespace` and `iid`).
- **Post.** Use `mcp__gitlab__manage_work_item` (action `comment`, with `namespace`, `iid`, and `body`). For an Epic, `namespace` is the group path. Set `internal: true` only when the user asks for an internal note.
- **Reply.** Use `manage_work_item` (action `reply`, with `namespace`, `iid`, `discussion_id`, and `body`). Get `discussion_id` from `list_discussions`.

The MCP refuses a `body` with a line that starts with `/` outside a code block, because GitLab would run it as a quick action. Rephrase the line, or put it in a code block.

## Fallback for a group-level work item

If the `comment` action fails for an Epic or another group-level work item, post the comment with GraphQL. Use the numeric ID from `browse_work_items` (action `get`):

```sh
glab api graphql --field query='
mutation($noteableId: NoteableID!, $body: String!) {
  createNote(input: {noteableId: $noteableId, body: $body}) { note { id url } errors }
}' --field noteableId="gid://gitlab/WorkItem/<numeric-id>" --field body="$(cat body.txt)"
```
