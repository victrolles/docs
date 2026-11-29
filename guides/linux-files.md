# Linux files and directories

## Navigate and list

| Command | What it does |
| --- | --- |
| `pwd` | Print the path to the current directory. |
| `cd projects` | Go into the `projects` directory. |
| `cd ..` | Go up one directory. |
| `cd ~` | Go to your home directory. |
| `cd -` | Return to the previous directory. |
| `ls` | List files and directories in the current directory. |
| `ls -l` | Show details such as permissions, owner, and size. The option uses a lowercase L. |
| `ls -1` | List one entry per line. The option uses the digit 1. |
| `ls -a` | Include hidden entries whose names start with a dot. |
| `ls -lah` | Combine detailed output, hidden entries, and readable file sizes. |
| `tree -L 2` | Show the directory tree up to two levels deep. Requires the `tree` package. |
| `find . -name 'notes.txt'` | Search the current directory and its subdirectories for that name. |

## Create, copy, move, and read

| Command | What it does |
| --- | --- |
| `mkdir projects` | Create a directory. |
| `mkdir -p projects/demo/src` | Create a directory and any missing parent directories. |
| `touch notes.txt` | Create an empty file if it does not exist, or update its timestamps. |
| `cp notes.txt backup.txt` | Copy a file. |
| `cp -r demo demo-backup` | Copy a directory and its contents. |
| `mv notes.txt draft.txt` | Rename a file. Use a directory as the destination to move it there. |
| `cat notes.txt` | Print the file's contents. |
| `less notes.txt` | Read a file one screen at a time. Press `q` to quit. |
| `rmdir empty-dir` | Remove an empty directory. |
| `rm -i notes.txt` | Ask for confirmation before deleting a file. |
| `rm -r old-project` | Delete a directory and its contents. |

## Permissions

| Command | What it does |
| --- | --- |
| `ls -ld projects` | Show details and permissions for the directory itself. |
| `chmod u+x script.sh` | Give the file's owner permission to run it. |
| `chmod 644 notes.txt` | Give the owner read and write access, and give the group and others read access. |

[GNU Coreutils manuals](https://manpages.debian.org/stable/coreutils/) · [Bash manual](https://manpages.debian.org/stable/bash/bash.1.en.html) · [Tree project](https://gitlab.com/OldManProgrammer/unix-tree)

[Back to contents](../README.md)
