# Work item links

Record a relationship between work items as a native link. Do not describe it only in prose. Boards, dependency views, and linked-item widgets do not show prose such as "blocked by #N".

When a description would say "blocks #N", "blocked by #N", "related to #N", "duplicate of #N", or "see #N", create the link instead. Use the `links` operation of the tracker's `<tracker>:work-items` skill (see `hosting`). You can keep a prose explanation when it adds context. The link is the canonical record.

To mark a duplicate, first move any useful content from the duplicate to the original, for example as a comment on the original. Then follow the duplicate steps of the `links` operation. They also close the duplicate at the `duplicate` stage.
