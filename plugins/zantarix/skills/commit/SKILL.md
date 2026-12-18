---
name: commit
description: Use to verify and commit staged or unstaged changes with a well-crafted commit message.
---

Commit the current changes following this project's standards. Perform the steps below in order, stopping and reporting any failures.

1. **Verify** the code quality using the appropriate verify-code skill for this project's language (`/rescript:verify-code` for ReScript/pnpm projects, `/rust:verify-code` for Rust/cargo projects), if any relevant source code or test files have changed. Fix any failures before proceeding.

2. Create a **changeset** using the `/changeset` skill if the commit contains releasable changes. Do **not** accept any related ADR — acceptance is a human-only gate via `/accept-adr`, decoupled from implementation, and never part of committing.

3. **Stage** changes: prefer adding specific files by name rather than `git add -A`. Never stage secrets, credentials, or large binaries.

4. **Draft** a commit message:
   - Follow Conventional Commit style for the message formatting. You can find a copy of this style guide in `commits.md`.
   - Run `git log --oneline -10` to match the existing commit message style.
   - Summarise the *why*, not the *what*.
   - Use the imperative mood in the subject line (e.g. "Add", "Fix", "Refactor").
   - Keep the subject line under 72 characters.
   - If the change is non-trivial, add a blank line followed by a short body.
   - If the change belongs to a work item, follow the `work-item-auto-close` rule. It decides whether the message may name the work item, and whether it needs a closing footer above the `Assisted-By` trailer.

5. **Commit** using a HEREDOC to preserve formatting. Fill in `{{MODEL_NAME}}` with your own display name and version (e.g. `Claude Sonnet 5`, `Claude Opus 4.8`), taken from your system prompt's model identification — never the bare word `Claude`:

   ```bash
   git commit -m "$(cat <<'EOF'
   <subject line>

   <optional body>

   Assisted-By: {{MODEL_NAME}}
   EOF
   )"
   ```

6. **Confirm** success with `git status` and report the commit hash and subject to the user.

**Safety rules (never violate):**

- Never amend an existing commit unless the user explicitly asks.
- Never force-push.
- Never skip hooks (`--no-verify`).
- Never push to the remote unless the user explicitly asks.
