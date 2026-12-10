# Tools Usage

## JSON

Use `jq` for JSON parsing, querying, and validation — not Python or other
ad-hoc scripts. For example, validate a file with `jq empty file.json`.

## Shell Commands

The static analyzer must be able to check every shell command. A command it
cannot check needs manual approval from the user, which slows the work down.

- Read and edit files with the read/write tools, not with Python, awk, sed,
  or other scripts run through the shell.
- Write the executable and its subcommands as literal text. Never put them in
  a variable, even to avoid repeating a long prefix. Variables are fine for
  arguments such as paths and filenames.

  Wrong: `A="adb -s localhost:20300"; $A push file /tmp/file`
  Right: `adb -s localhost:20300 push "$R/file" /tmp/file`

## Search

Do not run recursive filesystem operations (`find`, `grep -r`, `ls -R`, etc.)
outside the specific codebase or package you are working in, unless you have
been explicitly instructed to do so. In particular, never recurse from the
user's home directory: it contains multiple unrelated codebases that are large
in both size and number of files, and traversing them is slow and rarely
relevant to your task.
