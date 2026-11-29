# Git from the command line

Git tracks the history of your changes. GitHub hosts the remote repository so you can share that history.

## Clone a GitHub repository

```bash
git clone https://github.com/USERNAME/MY-REPO.git
cd MY-REPO
```

## Setup account

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Create and push a commit

```bash
git status
git add README.md
git diff --staged
git commit -m "Update the README"
git push
```

## Useful commands

| Command | What it does |
| --- | --- |
| `git status` | Show the current branch and the state of your files. |
| `git diff` | Show unstaged changes to tracked files. |
| `git log --oneline` | Show the commit history with one line per commit. |
| `git pull --ff-only` | Update the local branch when it can fast-forward. If the histories have diverged, the command stops. |
| `git switch -c my-branch` | Create a branch and switch to it. |
| `git push -u origin my-branch` | Push the new branch and set its upstream branch. |
| `git remote -v` | Show the URLs of your remotes. |

[Official Git reference](https://git-scm.com/docs) · [Pro Git book](https://git-scm.com/book/en/v2) · [Back to contents](../README.md)
