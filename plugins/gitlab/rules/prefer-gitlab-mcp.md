# GitLab tool selection

Use the GitLab MCP tools (`mcp__gitlab__*`) for all GitLab operations. Use the browse/manage tool pairs:

- `mcp__gitlab__browse_work_items` / `mcp__gitlab__manage_work_item`
- `mcp__gitlab__browse_merge_requests` / `mcp__gitlab__manage_merge_request`
- `mcp__gitlab__browse_mr_discussions` / `mcp__gitlab__manage_mr_discussion`

Other operations follow the same pattern. Each tool takes an `action` parameter (`list`, `get`, `create`, `update`, …). MR and discussion tools need a `project_id`. Get the project path from `git remote get-url origin`.

When GitLab is the tracker per the `hosting` rule, load the `gitlab:work-items` skill with the Skill tool for every work item operation. It says where the MCP is not enough and what to use instead.

For any other operation that the MCP does not support, use a predefined `glab` subcommand (for example `glab mr view <iid>`). Use `glab api` only when no subcommand exists.

Never use `curl` against the REST API directly.
