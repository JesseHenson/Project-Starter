# Git Workflow Guide

## Branch Strategy

### Branch Naming Convention
```
cursor/[type]/[brief-description]
```

**Types:**
- `feature` - New functionality
- `fix` - Bug fixes  
- `refactor` - Code restructuring
- `docs` - Documentation changes
- `chore` - Maintenance tasks

**Examples:**
- `cursor/feature/user-authentication`
- `cursor/fix/api-timeout-error`
- `cursor/refactor/payment-service`

### Daily Workflow

#### Starting New Work
```bash
# Check current status
git status
git branch

# Ensure you're on main and up to date
git checkout main
git pull origin main

# Create and switch to new branch
git checkout -b cursor/feature/new-feature

# Or create branch from specific commit
git checkout -b cursor/fix/bug-name abc1234
```

#### During Development
```bash
# Check what's changed
git status
git diff

# Stage changes
git add .
# or stage specific files
git add src/components/Header.tsx

# Commit with conventional commit message
git commit -m "feat: add user authentication system"

# Push branch (first time)
git push -u origin cursor/feature/new-feature

# Subsequent pushes
git push
```

#### Conventional Commits
```
feat: add new feature
fix: resolve bug in payment processing
docs: update API documentation  
style: format code with prettier
refactor: restructure user service
test: add unit tests for auth module
chore: update dependencies
```

## Branch Management

### Keeping Branch Updated
```bash
# Fetch latest changes
git fetch origin

# Rebase on main (preferred for clean history)
git rebase origin/main

# Or merge (if rebase causes issues)
git merge origin/main

# Force push after rebase (only to your feature branch)
git push --force-with-lease
```

### Handling Conflicts
```bash
# During rebase conflict
git status  # see conflicted files
# Edit conflicted files manually
git add resolved-file.ts
git rebase --continue

# Abort rebase if needed
git rebase --abort
```

### Stashing Work
```bash
# Save current work temporarily
git stash push -m "work in progress on auth"

# List stashes
git stash list

# Apply stash
git stash pop
# or
git stash apply stash@{0}

# Drop stash
git stash drop stash@{0}
```

## Pull Request Workflow

### Before Creating PR
```bash
# Ensure branch is up to date
git fetch origin
git rebase origin/main

# Run tests locally
npm test  # or appropriate test command
npm run lint
npm run type-check

# Push final changes
git push --force-with-lease
```

### Creating PR (via GitHub CLI)
```bash
# Install GitHub CLI first
# gh auth login

# Create PR
gh pr create --title "feat: add user authentication" --body "Implements login/logout functionality with JWT tokens"

# Create draft PR
gh pr create --draft --title "WIP: user authentication"

# View PR status
gh pr status
```

### PR Review Process
```bash
# Check out someone else's PR for review
gh pr checkout 123

# Test their changes
npm install
npm test

# Leave review comments via GitHub web interface
```

## Advanced Git Operations

### Interactive Rebase (Clean Up History)
```bash
# Rebase last 3 commits interactively
git rebase -i HEAD~3

# Common operations in interactive rebase:
# pick - keep commit as is
# reword - change commit message
# squash - combine with previous commit
# drop - remove commit entirely
```

### Cherry-picking
```bash
# Apply specific commit to current branch
git cherry-pick abc1234

# Cherry-pick without committing (for review)
git cherry-pick --no-commit abc1234
```

### Undoing Changes
```bash
# Undo last commit (keep changes staged)
git reset --soft HEAD~1

# Undo last commit (keep changes unstaged)
git reset HEAD~1

# Undo last commit (discard changes)
git reset --hard HEAD~1

# Undo specific file changes
git checkout HEAD -- file.ts
```

## Git Configuration

### Initial Setup
```bash
# User configuration
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Default branch name
git config --global init.defaultBranch main

# Editor
git config --global core.editor "code --wait"

# Helpful aliases
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm commit
git config --global alias.pl pull
git config --global alias.ps push
```

### Useful Git Aliases
```bash
# Add to ~/.gitconfig or use git config --global
[alias]
    st = status
    co = checkout
    br = branch
    cm = commit
    pl = pull
    ps = push
    unstage = reset HEAD --
    last = log -1 HEAD
    visual = !gitk
    tree = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
```

## Emergency Procedures

### Accidentally Committed to Main
```bash
# Create branch from current state
git branch cursor/fix/emergency-backup

# Reset main to previous state
git checkout main
git reset --hard HEAD~1  # or specific commit hash

# Push corrected main (DANGEROUS - coordinate with team)
git push --force-with-lease origin main

# Continue work on backup branch
git checkout cursor/fix/emergency-backup
```

### Lost Commits
```bash
# Find lost commits
git reflog

# Recover lost commit
git checkout lost-commit-hash
git checkout -b cursor/fix/recovered-work
```

### Branch Cleanup
```bash
# Delete local branch
git branch -d cursor/feature/completed-feature

# Delete remote branch
git push origin --delete cursor/feature/completed-feature

# Clean up tracking branches
git remote prune origin
```

## Best Practices

1. **Always create branch before making changes**
2. **Keep commits atomic and focused**
3. **Write clear commit messages**
4. **Rebase on main before creating PR**
5. **Test locally before pushing**
6. **Use `--force-with-lease` instead of `--force`**
7. **Delete branches after merging**
8. **Never rewrite history on shared branches**