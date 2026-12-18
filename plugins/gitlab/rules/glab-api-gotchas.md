# glab api gotchas

## `glab api` needs `--field` for an `@file` body

`glab api -f body=@path` silently posts the literal string `@path`. The `-f` flag is shorthand for `--raw-field`, which does not read `@file`. Use the long form `--field body=@path`. After any `glab api` POST that embeds file content, inspect the response body. Confirm that it does not contain a literal filename string.
