# Git Setup, Repository, and Status Commands

```bash
# Set the author name for repositories used by this account.
git config --global user.name "<author-name>"

# Set the author email for repositories used by this account.
git config --global user.email "<author-email>"

# Display the effective Git configuration and where each value came from.
git config --list --show-origin

# Create a new Git repository in the current directory.
git init

# Clone a remote repository into a new directory.
git clone <remote-url>

# Clone into a specific local directory.
git clone <remote-url> <directory-name>

# Show the current branch and working/staged changes.
git status

# Show a compact status format.
git status --short

# Show unstaged changes.
git diff

# Show changes already staged for the next commit.
git diff --staged

# Show concise commit history as a graph with branch names.
git log --oneline --graph --decorate --all

# Show one commit and its patch.
git show <commit-id>
```
