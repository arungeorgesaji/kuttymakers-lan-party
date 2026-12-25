# Git and GitHub Workshop

## Commands to Know

### Setup

| Command | Purpose |
|---|---|
| `git config --global user.name "Name"` | Set your name |
| `git config --global user.email "Email"` | Set your email |
| `git init` | Initialise a repository |
| `git clone <url>` | Clone a repository |

### Tracking changes

| Command | Purpose |
|---|---|
| `git status` | Check repository state |
| `git add <file>` | Stage a file |
| `git add .` | Stage all changes |
| `git commit -m "Message"` | Create a commit |
| `git log --oneline` | View commit history |
| `git diff` | View unstaged changes |

### Branching and merging

| Command | Purpose |
|---|---|
| `git branch` | List branches |
| `git switch <branch>` | Switch branches |
| `git switch -c <branch>` | Create and switch to a branch |
| `git merge <branch>` | Merge a branch into the current branch |

### GitHub synchronisation

| Command | Purpose |
|---|---|
| `git remote -v` | View remotes |
| `git remote add origin <url>` | Connect a remote repository |
| `git push -u origin <branch>` | Push and set upstream |
| `git push` | Push commits |
| `git pull` | Retrieve and integrate remote changes |

### Typical workflow

```bash
git switch -c my-feature
git add .
git commit -m "Implement feature"
git push -u origin my-feature
```

Then open a pull request on GitHub.
