# Work item auto-close

Some trackers close a work item when a change that names it merges. Other trackers link or close a work item when any text names it. Do not write closing text or a work item reference from habit.

When a commit or a change request completes a work item, get the closing text from the `auto-close` operation of the tracker's `<tracker>:work-items` skill (see `hosting`). Give the operation the forge that will merge the change, found per `hosting`. Put the closing text where the operation says. In a commit message, put it above the `Assisted-By` trailer.

If the answer is "none", do not add closing text. Tell the user that the work item must move to the `done` stage after the merge.

When a change does not complete a work item, mention the work item only in the form that the `auto-close` operation allows. If it allows no mention, do not name the work item in a commit message, a branch name, or the title or description of a change request.
