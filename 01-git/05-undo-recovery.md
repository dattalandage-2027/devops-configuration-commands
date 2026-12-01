# Git Undo and Recovery Commands

Inspect `git status`, `git diff`, and commit IDs before recovery operations.

```bash
# Remove a file from the staging area while preserving working-tree changes.
git restore --staged <file-path>

# Discard unstaged changes in one file; this is destructive.
git restore <file-path>

# Create a new commit that reverses an earlier shared commit.
git revert <commit-id>

# Move the local branch back while preserving changes in the staging area.
git reset --soft <commit-id>

# Move the local branch back while preserving changes in the working tree.
git reset --mixed <commit-id>

# Display local reference history for recovery.
git reflog

# Create a recovery branch pointing to a recovered commit.
git branch <recovery-branch-name> <commit-id>

# Apply one selected commit to the current branch.
git cherry-pick <commit-id>

# Abort an in-progress cherry-pick.
git cherry-pick --abort

# Push rewritten history only if the remote is still at the expected version.
git push --force-with-lease <remote-name> <branch-name>
```

`git reset --hard` can permanently discard uncommitted work and is intentionally
not presented as a routine command. Prefer `git revert` for shared history.
