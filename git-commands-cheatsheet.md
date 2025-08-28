# Git Commands Cheat Sheet

A compact, practical reference of everyday and advanced Git commands.

---

## Setup & Configuration
```bash
# Install check & version
git --version

# Set your identity (global)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Useful configs
git config --global init.defaultBranch main
git config --global pull.rebase false      # or true if you prefer rebase
git config --global core.editor "code --wait"
git config --global color.ui auto

# View config
git config --list --show-origin
```
---

## Starting a Repository
```bash
# Initialize new repo (in current folder)
git init

# Clone an existing repo
git clone <url>
git clone -b <branch> <url>  # specific branch
```
---

## Basic Workflow
```bash
# Check status & changes
git status
git diff                 # unstaged changes
git diff --staged        # staged changes

# Stage files
git add <file>
git add .                # stage all changes
git restore --staged <file>  # unstage

# Commit
git commit -m "Message"
git commit               # opens editor
git commit -am "Msg"     # stage tracked + commit

# Show commit history
git log --oneline --graph --decorate --all
git show <commit>        # view a commit or object
```
---

## Branching & Switching
```bash
# List/inspect branches
git branch
git branch -a            # include remotes

# Create/switch
git switch -c <new-branch>   # create + switch
git switch <branch>          # switch
# (older syntax) git checkout -b <new-branch>

# Rename or delete
git branch -m <new-name>
git branch -d <branch>       # delete (safe)
git branch -D <branch>       # force delete
```
---

## Syncing with Remotes
```bash
# Add/view remote
git remote add origin <url>
git remote -v

# Fetch & pull
git fetch                   # update refs only
git pull                    # fetch + merge current branch
git pull --rebase           # fetch + rebase

# Push
git push -u origin <branch> # set upstream
git push                    # subsequent pushes

# Change remote URL
git remote set-url origin <new-url>
```
---

## Merging & Rebasing
```bash
# Merge target branch into current
git merge <branch>

# Rebase current branch onto target
git rebase <branch>

# Resolve conflicts then continue/abort
git add <resolved-files>
git rebase --continue
git merge --continue
git rebase --abort
git merge --abort
```
---

## Stashing (Temp Shelve Work)
```bash
git stash push -m "note"    # save changes
git stash list
git stash show -p stash@{0} # inspect
git stash apply stash@{0}   # re-apply (keep in stash)
git stash pop               # apply + drop
git stash drop stash@{0}
```
---

## Undo & Repair
```bash
# Discard local changes in file
git restore <file>

# Revert a commit (new inverse commit)
git revert <commit>

# Reset HEAD (move branch ref)
git reset --soft <commit>   # keep index & working tree
git reset --mixed <commit>  # keep working tree (default)
git reset --hard <commit>   # WARNING: discard changes

# Recover with reflog (time machine of HEAD)
git reflog
git checkout <reflog-id>    # or: git switch --detach <id>
```
---

## Inspection & Search
```bash
git blame <file>            # who changed what/when
git grep "pattern"          # search in repo
git shortlog -sn            # contributors summary
git ls-files                # tracked files
git rev-parse HEAD          # get commit sha
```
---

## Tags & Releases
```bash
git tag                     # list
git tag -a v1.0 -m "v1.0"   # annotated tag
git push origin v1.0        # push single tag
git push origin --tags      # push all tags
```
---

## Submodules (If Your Repo Includes Other Repos)
```bash
git submodule add <url> path/
git submodule update --init --recursive
git submodule foreach git pull
```
---

## Worktrees (Multiple Working Copies of One Repo)
```bash
git worktree add ../path-to-worktree <branch>
git worktree list
git worktree remove ../path-to-worktree
```
---

## Cleaning Untracked Files
```bash
git clean -n                # preview
git clean -fd               # delete untracked files/dirs
```
---

## .gitignore Tips
```bash
# Create or edit ignore file
echo ".env" >> .gitignore
echo "node_modules/" >> .gitignore

# Useful examples
# *.log
# dist/
# .DS_Store
# venv/
```
---

## Credentials & SSH
```bash
# Generate SSH key (ed25519)
ssh-keygen -t ed25519 -C "you@example.com"
# Start agent & add key
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519

# Test connection
ssh -T git@github.com
```

---

## Common One-Liners
```bash
# Pretty graph
git log --oneline --graph --decorate --all

# Last commit files
git diff-tree --no-commit-id --name-only -r HEAD

# Fix last commit message
git commit --amend

# Squash last N commits into one (interactive)
git rebase -i HEAD~N
```
---

## Safety Notes
- Use `git reset --hard` with caution—it discards changes permanently.
- Always `git fetch` before rebasing/merging shared branches.
- Prefer `git revert` on public branches to keep history intact.

---

**Tip:** If you’re new, focus on: `clone`, `status`, `add`, `commit`, `log`, `switch`, `merge`, `pull`, `push`.  
As you grow, explore `rebase`, `stash`, `reflog`, `worktree`, and `submodule`.
