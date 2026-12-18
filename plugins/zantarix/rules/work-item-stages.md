# Work item stages

Keep the stage of a work item matched to the current stage of the work. Use the stage names of the work item tracker contract, not a tracker's own status values. Set a stage with the `status` operation of the tracker's `<tracker>:work-items` skill (see `hosting`).

The stages in order are `triage`, `ready`, `started`, and `done`.

- `blocked` is a side state of `started`. Use it when the work started but cannot continue until something else happens. When the work can continue, change it to `started` again. This is not a move backwards.
- `duplicate` and `wont-do` close a work item without completion. Use `duplicate` instead of `done` when it fits, and set it through the duplicate steps of `work-item-links`. Use `wont-do` only when the user directs it. If you think it fits, ask the user.

Never move a work item backwards. If it is at a later stage, leave it.
