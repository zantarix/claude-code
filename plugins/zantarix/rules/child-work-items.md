# Child work items

A work item can list pre-work that must happen before the main implementation. Create that pre-work as child work items of the work item. Do not write it as prose in the description. Examples of pre-work are writing an ADR, deciding between options, spike research, and dependency upgrades.

Use the `create` operation of the tracker's `<tracker>:work-items` skill (see `hosting`). The skill says what a child work item is on that tracker, for example a GitLab `Task` or a GitHub sub-issue.

Name a deliverable in each child's title ("Draft ADR for X"). Do not pose a question.

A work item that blocks this one is a different relationship. For that, follow `work-item-links`.
