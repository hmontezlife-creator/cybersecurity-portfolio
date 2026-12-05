# File permissions in Linux

## Project description

In this project, I reviewed and updated file and directory permissions in the `/home/researcher2/projects` directory so a research team's files follow least-privilege access rules. I used Linux commands to list every entry, including hidden files, interpret the 10-character permission strings, and change permissions with `chmod`. I removed write access for others where it was not allowed, locked down an archived hidden file, and restricted the `drafts` directory so only the `researcher2` user can access it.

## Check file and directory details

To check the permissions on every file and subdirectory in `/home/researcher2/projects`, including hidden files, I ran this command from that directory:

```bash
ls -la
```

The `-l` option displays the long listing, which includes the 10-character permission string for each entry. The `-a` option includes hidden files and directories, which are names that begin with a period (`.`). Without `-a`, a file such as `.project_x.txt` would not appear in the listing.

The current 10-character permission strings from that listing, including the `projects` directory itself (`.`) and its parent (`..`), are:

```text
drwxr-xr-x  .
drwxr-xr-x  ..
-rw--w----  .project_x.txt
drwx--x---  drafts
-rw-rw-rw-  project_k.txt
-rw-r-----  project_m.txt
-rw-rw-r--  project_r.txt
-rw-rw-r--  project_t.txt
```

These entries are owned by the `researcher2` user and the `research_team` group.

## Describe the permissions string

As one example, the 10-character string for `project_k.txt` is `-rw-rw-rw-`. This string reports the file type and the read, write, and execute permissions for the user (owner), the group, and others.

The first character is a hyphen (`-`), which means this is a regular file. A directory would begin with `d` instead.

The next three characters (`rw-`) are the user permissions: the owner can read and write the file, but cannot execute it. In each triplet, `r` is read, `w` is write, `x` is execute, and a hyphen means that permission is not granted.

The following three characters (`rw-`) are the group permissions: members of the file's group can also read and write the file, but cannot execute it.

The last three characters (`rw-`) are the permissions for others: everyone else can read and write the file, but cannot execute it.

## Change file permissions

The organization does not allow others to have write access to any files. After reviewing the permission strings, I found that `project_k.txt` was the only file that gave write access to others (`-rw-rw-rw-`). I removed only the others write permission and left others with read access, using:

```bash
chmod o-w project_k.txt
```

`chmod` does not print output when it succeeds. I confirmed the new permissions with:

```bash
ls -l project_k.txt
```

The updated 10-character string is `-rw-rw-r--`. The user and group can still read and write the file, but others can only read it.

## Change file permissions on a hidden file

`.project_x.txt` is a hidden file because its name begins with a period, which is why it only appears when I use `ls` with the `-a` option. The research team has archived this file. Its current permissions were `-rw--w----`: the user could read and write, the group could write but not read, and others had no access. The file should not have write permissions for anyone, and the user and group should be able to read it. I set those permissions with:

```bash
chmod u=r,g=r,o= .project_x.txt
```

This assigns read-only access to the user and group and removes all permissions for others, including any write access. `chmod` produced no output, which indicates success. I verified the change with:

```bash
ls -la .project_x.txt
```

The updated 10-character string is `-r--r-----`. The user and group can now read the archived file, and no one can write to it.

## Change directory permissions

The files and directories in `projects` belong to the `researcher2` user, and only `researcher2` should be allowed to access the `drafts` directory and its contents. The current permissions on `drafts` were `drwx--x---`: the owner had read, write, and execute, the group had execute only, and others had no permissions. Execute on a directory allows a user to enter it and access items inside, so the group execute bit still allowed group members to reach the directory's contents. I removed that permission with:

```bash
chmod g-x drafts
```

`chmod` produced no output on success. I confirmed the directory's own permissions, rather than its contents, with:

```bash
ls -ld drafts
```

The updated 10-character string is `drwx------`. Only the `researcher2` owner now has access to `drafts` and the files inside it.

## Summary

I began by listing all files and directories in `/home/researcher2/projects` with `ls -la` so I could read every permission string, including the hidden archive file. I then used `chmod` to apply the organization's access rules: I removed others' write access from `project_k.txt`, set `.project_x.txt` so the user and group can only read it and no one can write to it, and restricted `drafts` so only `researcher2` can access that directory and its contents. These changes apply least privilege to the research team's project files and reduce the risk of unauthorized changes or access.
