# Auto-close a GitLab work item from a change

A caller gives the work item and the forge that will merge the change. Answer with the closing text and the mention rule.

## Closing text

- **The forge is the GitLab instance of the work item.** Use `Closes #N` when the work item is in the project of the merge request. Use `Closes group/project#N` for a work item in another project. Put it in the merge request description, and as a footer line in a commit that completes the work item. GitLab closes the work item when the change reaches the default branch.
- **The work item is an Epic (`&N`).** The answer is "none". A `Closes` line does not close an Epic. After the merge, set the `done` stage with [status.md](status.md).
- **The forge is another system.** The answer is "none". GitLab cannot close a work item from a change on another forge.

## Mention rule

- **The forge is the GitLab instance of the work item.** A mention that does not close is allowed. Use `(#N)` for an Issue or a Task, `(group/project#N)` for one in another project, and `(&N)` for an Epic. For example, use it in the subject of a commit that does not complete the work item.
- **The forge is another system.** Use the full URL of the work item. A short reference links to an unrelated object on that forge.
- GitLab closes a work item when any form of close, fix, resolve, or implement comes before its reference. Examples are `Fixed #N`, `Implements #N`, and `Resolving #N`. Do not put any of these words before a reference that must stay open.
