# 🚀 Git Setup & Commands Guide

This guide provides a detailed reference for configuring and using **Git**, covering repository basics, commits, branching, merging, diffs, stashing, and undoing changes.

---

## ⚙️ 1. Configure Git

### Set global username
Sets your Git identity across all repositories.
```bash
git config --global user.name "Your Name"
```

### Set global email
```bash
git config --global user.email "your@email.com"
```

### Check current configuration
```bash
git config user.name
```
```bash
git config user.email
```

---

## 📂 2. Git Basics

- A **repository (repo)** is a workspace that tracks and manages files.  
- Always check if you are already in a repo before initializing a new one.  

### Check repo status
Shows tracked, untracked, staged, and unstaged files.
```bash
git status
```

### Initialize a new repository
Creates a new Git repository in the current folder.
```bash
git init
```

### Add files to staging
Stage specific files:
```bash
git add file1 file2
```

Stage all files:
```bash
git add .
```

### Commit changes
Opens an editor to enter a commit message.
```bash
git commit
```

Commit with an inline message:
```bash
git commit -m "Initial commit"
```

⚠️ **Important:** *Do not run `git init` inside an existing repository!*

---

## 📝 3. Commits

### Inline commit message
```bash
git commit -m "Your message"
```

### Amend last commit
Modify the most recent commit.  
- Useful for fixing commit message typos  
- Or adding forgotten files  
```bash
git commit --amend
```

### Commit all tracked changes
Skips staging step and commits modified files directly.
```bash
git commit -a -m "Quick commit"
```

### View commit history
Show detailed log:
```bash
git log
```

Show compact one-line log:
```bash
git log --oneline
```

### Ignore files
Create a `.gitignore` file to exclude unwanted files from version control.

---

## 🌿 4. Branching

### List branches
```bash
git branch
```

### List branches with details
```bash
git branch -v
```

### Create new branch (without switching)
```bash
git branch <branch-name>
```

### Delete branch
Safe delete (if merged):
```bash
git branch -d <branch-name>
```
Force delete:
```bash
git branch -D <branch-name>
```

### Rename branch
```bash
git branch -m <new-name>
```

### Switch branches
```bash
git switch <branch-name>
```
(Older alternative:)
```bash
git checkout <branch-name>
```

### Create & switch in one step
```bash
git switch -c <new-branch>
```
(Older alternative:)
```bash
git checkout -b <new-branch>
```

---

## 🔗 5. Merge

### Merge a branch into current branch
```bash
git merge <branch-name>
```

---

## 📊 6. Diff (Compare Changes)

### Show unstaged changes
```bash
git diff
```

### Show staged + unstaged changes compared to last commit
```bash
git diff HEAD
```

### Show staged changes
```bash
git diff --staged
```
```bash
git diff --cached
```

### Show changes in a specific file
```bash
git diff HEAD [filename]
```
```bash
git diff --staged [filename1] [filename2]
```

### Compare branches
```bash
git diff branch1..branch2
```

### Compare commits
```bash
git diff commit1..commit2
```

---

## 📦 7. Stash (Save Work Temporarily)

Use stash to save changes without committing them.

### Save changes to stash
```bash
git stash
```

### Apply changes but keep in stash
```bash
git stash apply
```
```bash
git stash apply stash@{stash_id}
```

### Apply changes and remove from stash
```bash
git stash pop
```

### Drop a stash entry
```bash
git stash drop stash@{0}
```

### Clear all stashes
```bash
git stash clear
```

---

## ⏪ 8. Undoing & Time Travel

### Checkout a past commit
Use `git log` to find commit hashes(First 7 digits of a commit hash).
```bash
git checkout <commit-hash>
```

### Move to parent commits
```bash
git checkout HEAD~1
```
- `HEAD~1` → one commit before HEAD  
- `HEAD~2` → two commits before HEAD  

### Switch back to last branch
```bash
git switch -
```

### Discard changes in a file
```bash
git checkout HEAD <file>
```
```bash
git checkout -- <file>
```

### Restore files
```bash
git restore <file-name>
```

Restore from a specific commit:
```bash
git restore --source HEAD~1 <file-name>
```

### Unstage files
```bash
git restore --staged <file-name>
```

### Reset commit (keep changes in working directory)
```bash
git reset <commit-hash>
```

### Hard reset (delete commit + changes)
```bash
git reset --hard <commit-hash>
```

### Revert a commit (safe)
Creates a new commit undoing the specified commit.
```bash
git revert <commit-hash>
```

> 🔑 **Rule of Thumb**  
- Use **`git revert`** for commits already shared with others  
- Use **`git reset`** for local/unshared commits  

---

## 🌐 9. GitHub Basics

**GitHub** is a hosting platform for Git repositories.  
You can put your own Git repos on GitHub, access them from anywhere, and share them with people around the world.

### Clone a repository
Make sure you are **not inside of a repo** when you clone!  
This creates a new repository on your machine with the full Git history.  
```bash
git clone <url>
```

### Generating SSH key
1. Generate key  
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```
2. Copy to clipboard  
```bash
cat ~/.ssh/id_ed25519.pub | clip
```
3. Add the SSH Key to your GitHub account.

---

### Getting Your Code on GitHub

**Option 1:** If you already have a local repo  
- Create a new repo on GitHub  
- Add it as a remote  
- Push your changes  

**Option 2:** If starting fresh  
- Create a new repo on GitHub  
- Clone it locally  
- Do your work  
- Push your changes  

---

### Remote Management

#### View existing remotes
```bash
git remote
```
```bash
git remote -v
```
Shows all remotes linked to your repository.

#### Add a new remote
A remote is both a URL and a label.  
```bash
git remote add <name> <url>
```
*When you clone a GitHub repo, the default remote name is `origin` (most people keep it).*
  
#### Rename a remote
```bash
git remote rename <old> <new>
```

#### Remove a remote
```bash
git remote remove <name>
```

---

### Pushing Code

#### Push a branch to a remote
```bash
git push <remote> <branch>
```

#### Push with custom mapping
```bash
git push <remote> <local-branch>:<remote-branch>
```

#### Push and set upstream (recommended)
This remembers the remote branch for future pushes.  
```bash
git push -u <remote> <branch>
```
Now you can simply run:
```bash
git push
```

---

## ✅ Final Notes
- Always check `git status` before running commands  
- Use branches for features & experiments  
- Commit often with meaningful messages  
- Use `.gitignore` to keep your repo clean
- Use `.gitkeep` to keep empty directory. 
- Be careful with **`reset --hard`** (it deletes work!)  




