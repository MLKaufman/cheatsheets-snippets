# Git Cheatsheet

A comprehensive guide to Git commands, workflows, and best practices.

## Basic Concepts

- **Repository**: A storage location for your project
- **Commit**: A snapshot of your changes
- **Branch**: A separate line of development
- **Remote**: A repository hosted on a server (e.g., GitHub)
- **Working Directory**: Your local project files
- **Staging Area**: Where you prepare commits
- **HEAD**: Pointer to the current branch/commit

## Installation

```bash
# macOS (using Homebrew)
brew install git

# Ubuntu
sudo apt-get update
sudo apt-get install git

# Windows
# Download from https://git-scm.com/download/win
```

## Basic Configuration

```bash
# Set your name and email
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Set default branch name
git config --global init.defaultBranch main

# Set default editor
git config --global core.editor "code --wait"

# View your configuration
git config --list
```

## Getting Started

```bash
# Initialize a new repository
git init

# Clone a repository
git clone https://github.com/username/repo.git

# Clone a specific branch
git clone -b branch_name https://github.com/username/repo.git

# Clone with depth limit (shallow clone)
git clone --depth 1 https://github.com/username/repo.git
```

## Basic Commands

### Status and Information

```bash
# Check repository status
git status

# View commit history
git log

# View commit history with graph
git log --graph --oneline --all

# View changes in working directory
git diff

# View staged changes
git diff --staged
```

### Making Changes

```bash
# Stage specific files
git add file1.txt file2.txt

# Stage all changes
git add .

# Stage specific parts of a file
git add -p file.txt

# Commit staged changes
git commit -m "Your commit message"

# Stage and commit in one command
git commit -am "Your commit message"

# Amend last commit
git commit --amend
```

### Branching

```bash
# List branches
git branch

# Create a new branch
git branch branch_name

# Switch to a branch
git checkout branch_name

# Create and switch to a new branch
git checkout -b branch_name

# Delete a branch
git branch -d branch_name

# Force delete a branch
git branch -D branch_name
```

### Merging and Rebasing

```bash
# Merge a branch into current branch
git merge branch_name

# Rebase current branch onto another
git rebase branch_name

# Abort a rebase
git rebase --abort

# Continue a rebase
git rebase --continue
```

## Remote Operations

### Managing Remotes

```bash
# List remotes
git remote -v

# Add a remote
git remote add origin https://github.com/username/repo.git

# Remove a remote
git remote remove origin

# Change remote URL
git remote set-url origin new_url
```

### Syncing with Remote

```bash
# Fetch changes from remote
git fetch origin

# Pull changes (fetch + merge)
git pull origin main

# Pull with rebase
git pull --rebase origin main

# Push changes to remote
git push origin main

# Force push (use with caution!)
git push -f origin main
```

## Advanced Operations

### Stashing

```bash
# Save changes temporarily
git stash

# List stashes
git stash list

# Apply most recent stash
git stash apply

# Apply specific stash
git stash apply stash@{n}

# Drop a stash
git stash drop stash@{n}

# Clear all stashes
git stash clear
```

### Resetting and Reverting

```bash
# Reset to specific commit (soft)
git reset --soft commit_hash

# Reset to specific commit (hard)
git reset --hard commit_hash

# Revert a commit
git revert commit_hash

# Reset to remote state
git reset --hard origin/main
```

### Cleaning

```bash
# Remove untracked files
git clean -f

# Remove untracked files and directories
git clean -fd

# Show what would be removed
git clean -n
```

## Best Practices

1. **Commit Messages**
   - Use present tense
   - Be specific and concise
   - Start with a verb
   - Example: "Add user authentication feature"

2. **Branching Strategy**
   - Use feature branches
   - Keep branches short-lived
   - Delete merged branches
   - Use meaningful branch names

3. **Workflow**
   - Pull before you push
   - Commit often
   - Test before you commit
   - Review changes before committing

4. **Security**
   - Don't commit sensitive data
   - Use .gitignore
   - Use SSH keys for authentication
   - Review changes before pushing

## Common Workflows

### Feature Development

```bash
# Create feature branch
git checkout -b feature/new-feature

# Make changes and commit
git add .
git commit -m "Add new feature"

# Push to remote
git push origin feature/new-feature

# Create pull request on GitHub
# After review and approval:
git checkout main
git pull origin main
git merge feature/new-feature
git push origin main
```

### Hotfix

```bash
# Create hotfix branch
git checkout -b hotfix/bug-fix

# Fix the bug and commit
git add .
git commit -m "Fix critical bug"

# Push to remote
git push origin hotfix/bug-fix

# Merge to main and develop
git checkout main
git merge hotfix/bug-fix
git push origin main

git checkout develop
git merge hotfix/bug-fix
git push origin develop
```

## Troubleshooting

```bash
# Recover deleted branch
git reflog
git checkout -b branch_name commit_hash

# Fix detached HEAD
git checkout main

# Resolve merge conflicts
# 1. Edit conflicted files
# 2. git add resolved files
# 3. git commit

# Undo last commit
git reset HEAD~1

# Recover lost commits
git reflog
git reset --hard commit_hash
```

## Useful Aliases

```bash
# Add these to your .gitconfig
[alias]
    st = status
    co = checkout
    br = branch
    ci = commit
    unstage = reset HEAD --
    last = log -1 HEAD
    visual = !gitk
```

## Git Hooks

Common hooks in `.git/hooks/`:
- `pre-commit`: Run before commit
- `post-commit`: Run after commit
- `pre-push`: Run before push
- `post-merge`: Run after merge

## Git Ignore

Common entries for `.gitignore`:
```
# Dependencies
node_modules/
vendor/

# Build outputs
dist/
build/

# Environment files
.env
.env.local

# IDE files
.idea/
.vscode/

# OS files
.DS_Store
Thumbs.db
``` 