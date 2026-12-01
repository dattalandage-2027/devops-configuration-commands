# Git Remote, Stash, and Tag Commands

## Remotes

```bash
# List configured remotes and their fetch/push URLs.
git remote --verbose

# Add a remote repository reference.
git remote add <remote-name> <remote-url>

# Download remote references without changing the current branch.
git fetch <remote-name>

# Fetch and remove remote-tracking references that no longer exist remotely.
git fetch --prune <remote-name>

# Integrate a remote branch into the current branch.
git pull <remote-name> <branch-name>

# Push a branch and configure its upstream tracking branch.
git push --set-upstream <remote-name> <branch-name>

# Push later commits after upstream tracking is configured.
git push
```

## Stash

```bash
# Temporarily store tracked working changes with a description.
git stash push --message "<stash-description>"

# List saved stashes.
git stash list

# Reapply a stash while keeping it in the stash list.
git stash apply <stash-reference>

# Reapply a stash and remove it after successful application.
git stash pop <stash-reference>
```

## Tags

```bash
# Create an annotated release tag.
git tag --annotate <tag-name> --message "<tag-message>" <commit-id>

# List tags.
git tag --list

# Push one tag to a remote.
git push <remote-name> <tag-name>

# Show the commit and metadata associated with a tag.
git show <tag-name>
```
