# File Permissions in Linux

**Course:** Tools of the Trade: Linux and SQL
**Skills:** `ls -la`, `chmod` (symbolic and octal), permission strings, principle of least privilege

## Project Description
I analyzed and updated file permissions for an organization's research team. Using Linux command-line tools, I audited current access settings, identified configurations that violated company policy, and modified permissions to restrict unauthorized access in line with the **principle of least privilege**.

## Check File and Directory Details
I navigated to the project folder and listed all contents, including hidden files:

```bash
cd /home/researcher2/projects
ls -la
```

- `ls` lists files and directories.
- `-l` shows the long listing format, including the 10-character permission string.
- `-a` shows hidden files (such as `.project_x.txt`).

```
drwxr-xr-x 3 researcher2 research_team 4096 Sep 10 13:46 .
drwxr-xr-x 3 researcher2 research_team 4096 Sep 10 14:47 ..
-rw--w---- 1 researcher2 research_team   46 Sep 10 13:46 .project_x.txt
drwx--x--- 2 researcher2 research_team 4096 Sep 10 13:46 drafts
-rw-rw-rw- 1 researcher2 research_team   46 Sep 10 13:46 project_k.txt
-rw-r----- 1 researcher2 research_team   46 Sep 10 13:46 project_m.txt
-rw-rw-r-- 1 researcher2 research_team   46 Sep 10 13:46 project_r.txt
-rw-rw-r-- 1 researcher2 research_team   46 Sep 10 13:46 project_t.txt
```

![ls -la audit](./images/01-ls-la-audit.png)

## Describe the Permission String
Example: `project_k.txt` → `-rw-rw-rw-`

| Position | Characters | Meaning |
|---|---|---|
| 1 | `-` | File type — a regular file (a `d` would indicate a directory) |
| 2–4 | `rw-` | **User (owner)** `researcher2`: read and write, no execute |
| 5–7 | `rw-` | **Group** `research_team`: read and write, no execute |
| 8–10 | `rw-` | **Other**: read and write, no execute |

## Change File Permissions
`project_k.txt` violated policy because **other** users had write access. I removed it:

```bash
chmod o-w project_k.txt
ls -l project_k.txt
# -rw-rw-r-- 1 researcher2 research_team 46 Sep 10 13:46 project_k.txt
```

![chmod project_k.txt](./images/02-chmod-project-k.png)

## Change Permissions on a Hidden File
The archived hidden file `.project_x.txt` must not be writable by anyone, but the owner and group must still be able to read it:

```bash
chmod 440 .project_x.txt
ls -la .project_x.txt
# -r--r----- 1 researcher2 research_team 46 Sep 10 13:46 .project_x.txt
```

![chmod hidden file](./images/03-chmod-hidden-file.png)

## Change Directory Permissions
The `drafts` directory contains sensitive files; only the owner `researcher2` should have access, with all group and other access removed:

```bash
chmod 700 drafts
ls -ld drafts
# drwx------ 2 researcher2 research_team 4096 Sep 10 13:46 drafts
```

![chmod drafts directory](./images/04-chmod-drafts-dir.png)

## Summary
I audited access settings with `ls -la` and corrected them using targeted `chmod` commands: removed public write access from project files, locked down the hidden archive file, and restricted the sensitive `drafts` directory to its owner. These changes protect data integrity, prevent unauthorized edits, and demonstrate basic access-control enforcement in Linux.

[← Back to labs](../README.md)
