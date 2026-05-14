# Git Complete Guide (Beginner to Interview Level)

---

# What is Git?

Git is a Version Control System.

It helps developers:

- track code changes
- work in teams
- restore old code
- create branches
- manage project history

---

# 1. Create New Git Repository

## Create Folder

```bash
mkdir my-project
cd my-project
```

## Initialize Git

```bash
git init
```

Meaning:
- Creates empty Git repository
- Git starts tracking project

---

# 2. Check Git Status

```bash
git status
```

Shows:
- modified files
- new files
- staged files

---

# 3. Add Files

## Add Single File

```bash
git add index.js
```

## Add All Files

```bash
git add .
```

Meaning:
- move files to staging area

---

# 4. Commit Changes

```bash
git commit -m "Added login page"
```

`-m` means:

> message

Commit = save snapshot of project.

Good commit messages:

```bash
git commit -m "Fix navbar responsive issue"
```

---

# 5. View Commit History

```bash
git log
```

Short version:

```bash
git log --oneline
```

Shows:
- commit id
- message
- author

---

# 6. Connect GitHub Repository

## Add Remote Repository

```bash
git remote add origin https://github.com/user/project.git
```

Check remote:

```bash
git remote -v
```

---

# 7. Push Code to GitHub

## First Push

```bash
git push -u origin main
```

After that:

```bash
git push
```

Meaning:
- upload local code to GitHub

---

# 8. Clone Existing Repository

```bash
git clone https://github.com/user/project.git
```

Downloads project from GitHub.

---

# 9. Pull Latest Changes

```bash
git pull
```

Meaning:
- download latest code from GitHub
- update local project

---

# 10. Create Branch

```bash
git branch feature-login
```

---

# 11. Show All Branches

```bash
git branch
```

Current branch shows:

```bash
* main
```

---

# 12. Switch Branch

```bash
git checkout feature-login
```

OR modern command:

```bash
git switch feature-login
```

---

# 13. Create + Switch Together

```bash
git checkout -b feature-login
```

OR:

```bash
git switch -c feature-login
```

---

# 14. Merge Branch

Go to main branch:

```bash
git checkout main
```

Merge:

```bash
git merge feature-login
```

Meaning:
- combine feature branch into main

---

# 15. Delete Branch

```bash
git branch -d feature-login
```

Force delete:

```bash
git branch -D feature-login
```

---

# 16. Git Stash

# What is Stash?

Temporarily save unfinished work without commit.

---

# Why Use Stash?

Suppose:
- you are working on Feature A
- suddenly urgent bug comes

But your code is incomplete.

Use:

```bash
git stash
```

Git safely hides your unfinished work.

Now switch branch:

```bash
git checkout main
```

Fix bug.

After finishing:

```bash
git stash pop
```

Your old work returns.

---

# Important Stash Commands

## Save Stash

```bash
git stash
```

## View Stash List

```bash
git stash list
```

## Restore Stash

```bash
git stash pop
```

## Delete Stash

```bash
git stash clear
```

---

# 17. Undo Changes

## Undo Modified File

```bash
git restore index.js
```

---

# 18. Remove File From Staging

```bash
git reset index.js
```

---

# 19. Reset Commits

## Soft Reset

```bash
git reset --soft HEAD~1
```

Removes commit but keeps changes.

## Hard Reset

```bash
git reset --hard HEAD~1
```

Deletes commit + changes permanently.

---

# 20. Git Fetch

```bash
git fetch
```

Difference:

| Command | Work |
|---|---|
| git fetch | only downloads changes |
| git pull | download + merge |

---

# 21. Git Rebase

```bash
git rebase main
```

Moves branch on top of latest main branch.

Used for:
- clean history
- avoiding unnecessary merge commits

---

# Merge vs Rebase

| Merge | Rebase |
|---|---|
| Keeps history | Cleaner history |
| Creates merge commit | No merge commit |
| Safer for teams | Advanced usage |

---

# 22. View Differences

## Compare Changes

```bash
git diff
```

## Compare Staged Changes

```bash
git diff --staged
```

---

# 23. Remove Git Tracking

```bash
git rm file.js
```

---

# 24. Rename Branch

```bash
git branch -m old-name new-name
```

---

# 25. Tags

Used for versions/releases.

```bash
git tag v1.0
```

Push tag:

```bash
git push origin v1.0
```

---

# 26. .gitignore File

Used to ignore files.

Example:

```bash
node_modules
.env
dist
```

Very important for security.

---

# Complete Real Project Flow

## Step 1

Clone project:

```bash
git clone url
```

## Step 2

Create feature branch:

```bash
git checkout -b login-feature
```

## Step 3

Work on code

## Step 4

Add files:

```bash
git add .
```

## Step 5

Commit:

```bash
git commit -m "Added login page"
```

## Step 6

Push:

```bash
git push origin login-feature
```

## Step 7

Create Pull Request on GitHub

## Step 8

Merge into main

---

# Interview Important Concepts

---

# What is HEAD?

HEAD points to:

> current active commit/branch

---

# What is Origin?

`origin` means:

> remote GitHub repository

---

# What is Staging Area?

Middle area before commit.

Flow:

```text
Working Directory → Staging Area → Commit
```

---

# What is Commit Hash?

Unique ID of commit.

Example:

```bash
a4f9d3c
```

---

# What is Detached HEAD?

When checking out specific commit instead of branch.

Example:

```bash
git checkout a4f9d3c
```

Not recommended for normal work.

---

# Common Interview Questions

## Q1: Difference Between Git and GitHub?

| Git | GitHub |
|---|---|
| Version control tool | Cloud hosting platform |
| Local system | Online platform |

---

## Q2: Difference Between Pull and Fetch?

| Pull | Fetch |
|---|---|
| download + merge | only download |

---

## Q3: Why Use Branches?

- parallel development
- safe coding
- team collaboration

---

## Q4: Why Use Stash?

To temporarily save unfinished work without commit.

---

## Q5: What is Merge Conflict?

When same code lines change in multiple branches.

---

# Most Used Daily Commands

```bash
git status
git add .
git commit -m "message"
git pull
git push
git checkout -b branch-name
git merge branch-name
git stash
git log --oneline
```

---

# Best Practices

✅ Commit small changes  
✅ Write meaningful commit messages  
✅ Pull before push  
✅ Use branches for features  
✅ Never push `.env` file  
✅ Use `.gitignore`

---

# One-Line Summary

Git helps developers safely track, manage, and collaborate on code using commits, branches, merging, and version history.

