# Using Linux commands to manage file permissions

**Status:** Complete

## Scenario
I reviewed and updated file and directory permissions in the `/home/researcher2/projects` directory so a research team's files follow least-privilege access rules.

## What I did
- Listed all files and directories, including hidden files, with `ls -la`.
- Interpreted the 10-character permission strings for the user, group, and others.
- Used `chmod` to remove others' write access from `project_k.txt`, set `.project_x.txt` to read-only for the user and group, and restrict the `drafts` directory so only the `researcher2` user can access it.

## Results
- `project_k.txt` changed from `-rw-rw-rw-` to `-rw-rw-r--`.
- `.project_x.txt` changed from `-rw--w----` to `-r--r-----`.
- `drafts` changed from `drwx--x---` to `drwx------`.

## Skills demonstrated
- Checking file and directory permissions with `ls -la`
- Interpreting Linux permission strings
- Updating permissions with `chmod`
- Managing hidden files and directory access

## Files
- [File permissions in Linux write-up](File-permissions-in-Linux.md)
