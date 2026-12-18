# Hosting

The tracker holds the work items. The forge hosts the code and its change requests. A project can use a different tracker and forge. Do not assume that one identifies the other.

This rule covers the project's own work items and code. A skill that names a fixed repository, such as `memory-reconciliation`, uses that repository as the skill says.

A project states its hosting in `.claude/rules/project-hosting.md`, in this form. Add the host in parentheses only when it is not the public one:

```text
Forge: GitLab (gitlab.example.com)
Tracker: JIRA (example.atlassian.net)
```

## Find the tracker

Stop at the first step that gives an answer:

1. The reference form. A URL gives its host. A `PROJECT-123` reference is JIRA.
2. A statement in a project rule, such as `.claude/rules/project-hosting.md`, or in the project's `CLAUDE.md`.
3. Only one `<tracker>:work-items` skill is available.
4. Ask the user.

After you know the tracker, find the owner and repository. Stop at the first source that gives them:

1. The reference, when it is a URL or names the owner and repository (`owner/repo#14`).
2. The project statement, when it gives a project path after the host (`Tracker: GitLab (gitlab.com/group/tracker)`).
3. The `origin` remote, when its host is the tracker host.
4. Ask the user.

The skill for a tracker is the `*:work-items` skill whose description names that tracker. For every work item operation, load the tracker's `<tracker>:work-items` skill with the Skill tool. Follow its instructions for the operation.

If the project states its tracker and no `<tracker>:work-items` skill is available for it, refuse the work item operation. Tell the user which plugin is missing. Do not use another tracker's skill, and do not call the tracker's CLI or API directly.

## Find the forge

Stop at the first step that gives an answer:

1. A statement in a project rule, such as `.claude/rules/project-hosting.md`, or in the project's `CLAUDE.md`.
2. The `origin` host, when the description of one `*:change-requests` skill names that host. Any other host gives no answer at this step.
3. Only one `*:change-requests` skill is available. This is weak evidence, because a forge plugin can also be a tracker plugin.
4. Ask the user.

The skill for a forge is the `*:change-requests` skill whose description names that forge. To open a change request, read its review comments, or post a review, load that skill with the Skill tool and follow its operation. For any other request to the forge, follow the rules of the forge's plugin.

If the project states its forge and no `<forge>:change-requests` skill is available for it, refuse every request to that forge. Tell the user which plugin is missing. Do not use another forge's skill, and do not call the forge's CLI or API directly.
