# Git Commit and Branch Commands

```bash
# Stage one file for the next commit.
git add <file-path>

# Interactively select parts of changed files to stage.
git add --patch

# Stage all changes in the repository working tree.
git add --all

# Create a commit from staged changes.
git commit --message "<commit-message>"

# Correct the latest local commit using currently staged changes.
git commit --amend

# List local branches.
git branch

# List local and remote-tracking branches.
git branch --all

# Create a new branch without switching to it.
git branch <branch-name>

# Create and switch to a new branch.
git switch --create <branch-name>

# Switch to an existing branch.
git switch <branch-name>

# Rename the current branch.
git branch --move <new-branch-name>

# Delete a fully merged local branch.
git branch --delete <branch-name>

# Show branches already merged into the current branch.
git branch --merged
```
