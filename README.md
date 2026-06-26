# 🚨 Git Survival Guide

---

# 🚀 What is Git?

## 🤔 Definition

Git is a **Distributed Version Control System (DVCS)** that helps developers track changes in their projects.

Think of Git as a **time machine** for your code.

Every time you make meaningful progress, Git can save a snapshot of your project.

If something goes wrong later, you can always go back to a previous version.

---

## 💡 What can Git do?

Git helps you:

- Track every change in your project
- Restore older versions
- Work safely using branches
- Collaborate with other developers
- Find bugs easily
- Merge code from teammates
- Maintain project history

---

## ✅ Advantages of Git

✔ Open Source

✔ Fast

✔ Lightweight

✔ Distributed

✔ Supports collaboration

✔ Maintains complete history

✔ Works offline

---

# 🌍 Git vs GitHub

One of the biggest misconceptions among beginners is thinking Git and GitHub are the same.

They're not.

---

## 📌 What is Git?

Git is software installed on your computer.

Its job is to track changes in your project.

Git works completely offline.

---

## 📌 What is GitHub?

GitHub is a cloud platform that hosts Git repositories online.

It allows developers to:

- Share projects
- Collaborate
- Open Pull Requests
- Review code
- Contribute to Open Source

GitHub uses Git internally.

---

## 📊 Git vs GitHub

| Git | GitHub |
|------|---------|
| Software | Cloud Platform |
| Installed on Computer | Website |
| Tracks Changes | Hosts Repositories |
| Works Offline | Requires Internet |
| Version Control | Collaboration Platform |

---

# 💻 Installing Git

Download Git from the official website:

https://git-scm.com/downloads

After installation, verify that Git is installed correctly.

```bash
git --version
```

### Output

```
git version 2.xx.x
```

If you see the version number, Git has been installed successfully.

---

# ⚙ Git Configuration

Before using Git, configure your name and email.

These details will appear in every commit you make.

---

## Set Username

```bash
git config --global user.name "Your Name"
```

Example

```bash
git config --global user.name "Srushti Ahire"
```

---

## Set Email

```bash
git config --global user.email "your@email.com"
```

Example

```bash
git config --global user.email "srushti@gmail.com"
```

---

## Why is this required?

Whenever you create a commit,

Git stores

- Your Name
- Your Email
- Date
- Commit Message

This helps identify who made each change.

---

## View Current Configuration

```bash
git config --list
```

This displays all configured Git settings.

---

## Change Username

```bash
git config --global user.name "New Name"
```

---

## Change Email

```bash
git config --global user.email "new@email.com"
```

---

# 📂 Creating Your First Repository

A **Repository (Repo)** is simply a folder whose changes are tracked by Git.

There are two ways to get a repository.

---

## Method 1 — Create a New Repository

Create a new folder.

Move into it.

Initialize Git.

```bash
mkdir my-project

cd my-project

git init
```

---

## What does `git init` do?

This command initializes a Git repository.

Git creates a hidden folder called:

```
.git
```

This folder stores:

- Commit History
- Branch Information
- Configuration
- Logs
- References

Without this folder,

Git cannot track your project.

---

## Method 2 — Clone an Existing Repository

If the project already exists on GitHub,

clone it.

```bash
git clone https://github.com/username/project.git
```

Example

```bash
git clone https://github.com/CodeSrushti-3105/git-survival-guide.git
```

Git automatically downloads

- Project Files
- Complete Commit History
- Branches

---

## Difference: `git init` vs `git clone`

| git init | git clone |
|-----------|------------|
| Creates a new repository | Downloads an existing repository |
| Used for new projects | Used for existing projects |
| No project files | Downloads all files |
| No commit history | Includes complete history |

---

# 📝 Useful Beginner Commands

## Check Repository Status

```bash
git status
```

### What does it do?

This is one of the most frequently used Git commands.

It tells you:

- Current branch
- Modified files
- Untracked files
- Staged files
- Files ready to commit

---
# 🔄 Git Workflow

Git follows a simple workflow to track your code changes.

```text
Working Directory
      │
git add
      ▼
Staging Area
      │
git commit
      ▼
Local Repository
      │
git push
      ▼
GitHub
```

---

## 📂 Working Directory

**What is it?**

The Working Directory is your project folder where you create, edit, or delete files.

**Why do we need it?**

This is where all changes begin before Git starts tracking them.

---

## 📦 Staging Area

**What is it?**

A temporary area where you select the files you want to include in the next commit.

**Command**

```bash
git add .
```

or

```bash
git add filename
```

**Difference**

| Command | Description |
|----------|-------------|
| `git add .` | Stage all changes |
| `git add file` | Stage only one file |

---

## 💾 Commit

**What is it?**

A commit is a snapshot of your project at a specific point in time.

**Command**

```bash
git commit -m "Add login page"
```

**Tip**

Write meaningful commit messages like:

✅ `Add login page`

❌ `Done`

---

## ☁️ Push

**What is it?**

Uploads your local commits to the remote repository (GitHub).

**Command**

```bash
git push
```

> **Note:** `git push` only uploads commits. It does not save your changes.

---

## 📋 Status

**What is it?**

Shows the current state of your repository.

**Command**

```bash
git status
```

It tells you:

- Modified files
- Staged files
- Untracked files
- Current branch
# 🌿 Branches

## 🤔 What is a Branch?

A branch is an independent line of development. It lets you work on new features or fixes without affecting the main codebase.

## 🎯 Why do we need it?

- Work on multiple features independently.
- Prevent breaking the `main` branch.
- Make collaboration easier.

---

## 🛠️ Commands

### List all branches

```bash
git branch
```

### Create a new branch

```bash
git branch feature-login
```

### Switch to a branch

```bash
git switch feature-login
```

### Create and switch in one command

```bash
git switch -c feature-login
```

---

## 📌 Difference

| Command | Purpose |
|---------|---------|
| `git branch` | Create/List branches |
| `git switch` | Switch branches |
| `git switch -c` | Create and switch together |

---

## 💡 Example

```bash
git switch -c feature-login
```

Now all your changes will be made inside `feature-login` instead of `main`.

---

## ⚠️ Best Practice

Never work directly on the `main` branch.
Always create a feature branch first.

---

# 🔀 Merge

## 🤔 What is Merge?

Merge combines changes from one branch into another.

## 🎯 Why do we need it?

After completing a feature, merge it into the main branch.

---

## 🛠️ Command

```bash
git merge feature-login
```

---

## 💡 Example

```text
main
  │
  ├───────────────┐
  │               │
feature-login     │
  │               │
  └──── Merge ───▶│
```

---

## ⚠️ Note

Merge may create **merge conflicts** if the same lines were modified in different branches.

---

# 🌍 Clone vs Fork

## 🤔 What is Clone?

Creates a local copy of an existing repository.

```bash
git clone <repository-url>
```

---

## 🤔 What is Fork?

Creates **your own copy** of someone else's GitHub repository.

Used mainly in Open Source contributions.

---

## 📊 Difference

| Clone | Fork |
|-------|------|
| Local copy | GitHub copy |
| Command | GitHub Feature |
| Used to work locally | Used before contributing |

---

# 🔗 Origin vs Upstream

## 🤔 What is Origin?

`origin` points to **your repository** (your fork).

Example:

```text
origin → github.com/your-username/project
```

---

## 🤔 What is Upstream?

`upstream` points to the **original repository**.

Example:

```text
upstream → github.com/original-owner/project
```

---

## 📊 Difference

| Origin | Upstream |
|---------|----------|
| Your GitHub repository | Original repository |
| Default remote after clone | Added manually after forking |

---

## 💡 Workflow

```text
Original Repository
          │
        Fork
          │
Your GitHub Repository
          │
        Clone
          │
     Your Computer
```

---

# ⬇️ Git Fetch vs Git Pull

## 🤔 What is Fetch?

Downloads the latest changes from the remote repository **without** merging them.

```bash
git fetch
```

---

## 🤔 What is Pull?

Downloads the latest changes **and automatically merges** them into your current branch.

```bash
git pull
```

---

## 📊 Difference

| Fetch | Pull |
|--------|------|
| Downloads changes | Downloads + Merges |
| Safe | Changes your branch |
| Lets you review first | Directly updates your branch |

---

## 💡 Tip

Use `git fetch` when you want to review incoming changes before merging.

Use `git pull` when you're ready to update your branch immediately.

---

# 📥 Pull Request (PR)

## 🤔 What is a Pull Request?

A Pull Request (PR) is a request to merge your changes into another branch, usually `main`.

It allows others to review your code before merging.

---

## 📌 Typical Workflow

```text
Create Branch
      │
Make Changes
      │
Commit
      │
Push
      │
Open Pull Request
      │
Code Review
      │
Merge
```

---

## 💡 Why are Pull Requests important?

- Code review
- Team collaboration
- Catch bugs before merging
- Maintain code quality

# 🚫 .gitignore

## 🤔 What is `.gitignore`?

`.gitignore` is a file that tells Git which files or folders **should not be tracked**.

---

## 🎯 Why do we need it?

Some files should never be committed, such as:

- `node_modules/`
- `.env`
- Build folders
- Temporary files
- IDE settings

---

## 🛠️ Example

```gitignore
node_modules/
.env
dist/
build/
.vscode/
```

> **Note:** If a file is already tracked by Git, adding it to `.gitignore` won't stop tracking it.

---

# 📜 Git Log

## 🤔 What is `git log`?

Shows the complete history of commits in your repository.

---

## 🛠️ Commands

### View all commits

```bash
git log
```

### View commits in one line

```bash
git log --oneline
```

### Show commit graph

```bash
git log --graph --oneline
```

---

## 💡 Why is it useful?

- View project history
- Find commit IDs
- Check previous changes
- Debug issues

---

# 🔍 Git Diff

## 🤔 What is `git diff`?

Shows the difference between two versions of your code.

---

## 🛠️ Commands

### Compare modified files

```bash
git diff
```

### Compare staged files

```bash
git diff --staged
```

### Compare two commits

```bash
git diff <commit1> <commit2>
```

---

## 💡 Why is it useful?

Before committing, always check what has changed.

---

# 📦 Git Stash

## 🤔 What is `git stash`?

Temporarily saves your uncommitted changes without creating a commit.

---

## 🎯 Why do we need it?

Imagine you're working on a feature, and suddenly you need to fix an urgent bug.

Instead of making a half-finished commit, stash your work.

---

## 🛠️ Commands

### Save changes

```bash
git stash
```

### View all stashes

```bash
git stash list
```

### Apply latest stash

```bash
git stash apply
```

### Apply and remove stash

```bash
git stash pop
```

### Delete a stash

```bash
git stash drop
```

### Clear all stashes

```bash
git stash clear
```

---

## 📊 Difference

| Command | Description |
|----------|-------------|
| `git stash` | Save changes |
| `git stash apply` | Apply stash (keeps it) |
| `git stash pop` | Apply & remove stash |

---

# ↩️ Git Reset

## 🤔 What is `git reset`?

Moves the current branch back to a previous commit.

It can also remove staged changes or discard local changes.

---

## 🛠️ Commands

### Soft Reset

```bash
git reset --soft HEAD~1
```

Keeps your changes staged.

---

### Mixed Reset (Default)

```bash
git reset HEAD~1
```

Keeps your changes but unstages them.

---

### Hard Reset

```bash
git reset --hard HEAD~1
```

Deletes commits **and** local changes permanently.

⚠️ **Use with caution!**

---

## 📊 Difference

| Type | Commit | Staging | Working Directory |
|------|---------|----------|------------------|
| Soft | ❌ Remove | ✅ Keep | ✅ Keep |
| Mixed | ❌ Remove | ❌ Remove | ✅ Keep |
| Hard | ❌ Remove | ❌ Remove | ❌ Remove |

---

# 🔄 Git Revert

## 🤔 What is `git revert`?

Creates a new commit that **undoes** a previous commit.

Unlike `git reset`, it **does not delete history**.

---

## 🛠️ Command

```bash
git revert <commit-id>
```

---

## 🎯 When should you use it?

Use `git revert` when the commit has already been pushed and shared with others.

---

## 📊 Reset vs Revert

| Git Reset | Git Revert |
|------------|------------|
| Removes history | Preserves history |
| Rewrites commits | Creates a new commit |
| Best for local changes | Best for shared repositories |

---

# ✏️ Git Commit --amend

## 🤔 What is `git commit --amend`?

Updates the **most recent commit** instead of creating a new one.

---

## 🛠️ Command

```bash
git commit --amend
```

---

## 🎯 Use Cases

- Fix a typo in the commit message
- Add forgotten files to the last commit

> **Avoid amending commits that have already been pushed to a shared repository.**

---

# 💡 Daily Workflow Example

```text
Create File
      │
Edit File
      │
git status
      │
git add .
      │
git diff --staged
      │
git commit -m "Meaningful message"
      │
git push
```

This is the workflow you'll use most often while working with Git.

# 🍒 Git Cherry-pick

## 🤔 What is `git cherry-pick`?

Copies a specific commit from one branch and applies it to another branch.

---

## 🛠️ Command

```bash
git cherry-pick <commit-id>
```

---

## 🎯 When to Use?

- Move a single commit to another branch.
- Apply a bug fix without merging the entire branch.

---

# 🧩 Git Rebase

## 🤔 What is `git rebase`?

Moves your branch on top of another branch, creating a cleaner commit history.

---

## 🛠️ Command

```bash
git rebase main
```

---

## 📊 Merge vs Rebase

| Merge | Rebase |
|--------|---------|
| Preserves history | Creates cleaner history |
| Creates merge commit | No merge commit |
| Better for teams | Better for local cleanup |

> ⚠️ Avoid rebasing commits that are already shared with others.

---

# 🩺 Git Bisect

## 🤔 What is `git bisect`?

Helps find the commit that introduced a bug using **binary search**.

---

## 🛠️ Commands

```bash
git bisect start
git bisect bad
git bisect good <commit-id>
git bisect reset
```

---

## 🎯 Why Use It?

Instead of checking every commit manually, Git automatically narrows down the problematic commit.

---

# 💎 Best Practices

- ✅ Commit frequently.
- ✅ Write meaningful commit messages.
- ✅ Keep commits small and focused.
- ✅ Create feature branches.
- ✅ Pull before pushing.
- ✅ Never commit secrets or `.env` files.
- ✅ Review code before merging.
- ✅ Use `.gitignore` wisely.

---

# ❌ Common Beginner Mistakes

| Mistake | Solution |
|----------|----------|
| Forgetting `git add` | Stage files before committing |
| Committing to `main` | Use feature branches |
| Bad commit messages | Write meaningful messages |
| Ignoring `.gitignore` | Exclude unnecessary files |
| Force pushing blindly | Understand the impact first |
| Not pulling before pushing | Sync with remote regularly |
| Confusing Git & GitHub | Learn the difference |
| Panicking during merge conflicts | Read and resolve conflicts carefully |

---

# ⚡ Git Cheat Sheet

```bash
# Repository
git init
git clone <url>

# Configuration
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# Status
git status

# Staging
git add .
git add <file>

# Commit
git commit -m "message"
git commit --amend

# Push & Pull
git push
git pull
git fetch

# Branches
git branch
git switch <branch>
git switch -c <branch>
git merge <branch>

# Logs
git log
git log --oneline
git log --graph --oneline

# Compare
git diff
git diff --staged

# Stash
git stash
git stash pop
git stash apply
git stash list

# Undo
git reset --soft HEAD~1
git reset HEAD~1
git reset --hard HEAD~1
git revert <commit-id>

# Advanced
git cherry-pick <commit-id>
git rebase main
git bisect start
```

---

# 📚 Resources

- 📖 Official Git Documentation: https://git-scm.com/docs
- 📘 Pro Git Book: https://git-scm.com/book/en/v2
- 🌐 GitHub Docs: https://docs.github.com
- 🚀 My Git Learning Website: *(Add your website link)*
- 📝 My Medium Blog: *(Add your Medium article link)*

---

# ⭐ If this repository helped you

If you found these notes useful:

- ⭐ Star this repository
- 🍴 Fork it
- 🛠️ Contribute improvements
- 📢 Share it with others learning Git

Happy Coding! 🚀
