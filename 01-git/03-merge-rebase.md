# Git Merge and Rebase Commands

```bash
# Merge another branch into the current branch.
git merge <branch-name>

# Stop an in-progress merge and return to the pre-merge state when possible.
git merge --abort

# Reapply current-branch commits on top of another branch.
git rebase <base-branch>

# Continue a rebase after resolving and staging conflicts.
git rebase --continue

# Stop an in-progress rebase and restore the original branch state.
git rebase --abort

# Interactively edit, reorder, squash, or drop recent local commits.
git rebase --interactive HEAD~<commit-count>

# Display files that still contain unresolved conflicts.
git diff --name-only --diff-filter=U

# Stage a file after resolving its conflicts.
git add <resolved-file-path>
```

Rebase changes commit IDs. Avoid rebasing a shared branch unless the team has
explicitly agreed to rewrite that history.
