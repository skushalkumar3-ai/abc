# GitLab Practical Experiments

A collection of Git and GitHub practical lab experiments covering repository initialization, branching, merging, remote collaboration, tags, cherry-picking, and Git history management.

This repository contains practical commands, explanations, and examples useful for understanding Git operations and preparing for laboratory examinations.

---

## Table of Contents

1. [Configuration and First Commit](#1-configuration-and-first-commit)
2. [Branch Creation and Merging](#2-branch-creation-and-merging)
3. [Git Stash Operations](#3-git-stash-operations)
4. [Cloning and Pushing to GitHub](#4-cloning-and-pushing-to-github)
5. [Fetching and Rebasing](#5-fetching-and-rebasing)
6. [Merging with Custom Commit Message](#6-merging-with-custom-commit-message)
7. [Git Tags and Releases](#7-git-tags-and-releases)
8. [Cherry-Pick Operations](#8-cherry-pick-operations)
9. [Analysing Git History](#9-analysing-git-history)
10. [Filtering Commits by Author and Date](#10-filtering-commits-by-author-and-date)
11. [Displaying Last Five Commits](#11-displaying-last-five-commits)
12. [Reverting and Modifying Commits](#12-reverting-and-modifying-commits)

---

# 1. Configuration and First Commit

**Objective:** Configure Git identity and perform the first commit.

### Commands

```bash
# Create directory
mkdir test
cd test

# Configure Git identity
git config --global user.name "Your Name"
git config --global user.email "yourmail@gmail.com"

# Initialize repository
git init

# Create file
echo "Git installation completed successfully." > notes.txt

# Check repository status
git status

# Add file to staging area
git add notes.txt

# Commit changes
git commit -m "Initial commit: Add notes.txt"

# Display commit history
git log --oneline
```

### Explanation

- `git init` initializes a new Git repository.
- `git config` configures the username and email.
- `git status` displays the current working tree status.
- `git add` moves files to the staging area.
- `git commit` saves staged changes.
- `git log --oneline` displays commit history in a compact format.

---

# 2. Branch Creation and Merging

**Objective:** Create a new branch, perform changes, and merge it into the master branch.

### Commands

```bash
# Initialize repository
git init

# Create example.txt
echo "Example file" > example.txt

# Stage and commit
git add .
git commit -m "Add example file"

# Create feature branch
git branch feature-login

# Switch to feature branch
git switch feature-login

# Create login.txt
echo "Login feature" > login.txt

# Stage and commit
git add login.txt
git commit -m "Add login feature"

# Switch to master
git switch master

# Merge feature branch
git merge feature-login

# Display files
ls
```

### Explanation

- `git branch` creates a new branch.
- `git switch` changes the current branch.
- `git merge` combines changes from another branch into the current branch.
- `ls` displays the files in the current directory.

---

# 3. Git Stash Operations

**Objective:** Temporarily save uncommitted changes and restore them later.

### Commands

```bash
# Switch to feature branch
git switch feature-login

# Create a.txt
echo "First information" > a.txt

# Stage and commit
git add a.txt
git commit -m "Add a.txt"

# Modify the file
echo "Additional information" >> a.txt

# Save uncommitted changes
git stash

# Switch to master
git switch master

# Create p1.txt
echo "Master branch file" > p1.txt

# Stage and commit
git add p1.txt
git commit -m "Add p1.txt"

# Return to feature branch
git switch feature-login

# Restore stashed changes
git stash apply

# Display stash list
git stash list
```

### Important Stash Commands

| Command | Description |
|---|---|
| `git stash` | Temporarily saves uncommitted changes. |
| `git stash list` | Displays all saved stashes. |
| `git stash apply` | Restores changes without deleting the stash. |
| `git stash pop` | Restores changes and removes the applied stash. |
| `git stash drop` | Deletes a particular stash. |

---

# 4. Cloning and Pushing to GitHub

**Objective:** Clone a remote repository, create files, commit changes, and push them to GitHub.

### Commands

```bash
# Navigate to working directory
cd /d/test

# Clone remote repository
git clone https://github.com/USERNAME/test1.git

# Enter repository
cd test1

# Create notes.txt
echo "Git initialization" > notes.txt
echo "Git staging" >> notes.txt
echo "Git committing" >> notes.txt

# Stage file
git add notes.txt

# Commit changes
git commit -m "Add workflow notes"

# Check repository status
git status

# Display commit history
git log --oneline

# Push changes to GitHub
git push origin master
```

### Explanation

- `git clone` downloads a remote repository to the local machine.
- `git remote -v` displays remote repository URLs.
- `git push` uploads local commits to the remote repository.
- `origin` represents the default remote repository name.

---

# 5. Fetching and Rebasing

**Objective:** Fetch the latest remote changes and rebase the local branch onto the updated remote branch.

### Commands

```bash
# Clone repository
git clone https://github.com/USERNAME/test1.git

# Enter repository
cd test1

# Create notes.txt
echo "Git workflow" > notes.txt

# Stage and commit
git add notes.txt
git commit -m "Add notes"

# Push local changes
git push origin master

# Fetch remote changes
git fetch origin

# Rebase local branch
git rebase origin/master

# Push updated changes
git push origin master
```

### Explanation

- `git fetch` downloads remote changes without automatically integrating them.
- `git rebase` reapplies local commits on top of another branch.
- `git push` uploads the updated commits to GitHub.

**Note:** If conflicts occur during rebase, resolve them, stage the corrected files, and execute:

```bash
git rebase --continue
```

---

# 6. Merging with Custom Commit Message

**Objective:** Merge feature-branch into master using a custom commit message.

### Commands

```bash
# Clone repository
git clone https://github.com/USERNAME/test1.git
cd test1

# Create f1.txt
echo "Semester subjects" > f1.txt

# Stage and commit
git add f1.txt
git commit -m "Add semester subjects"

# Create feature branch
git branch feature-branch

# Push master
git push origin master

# Switch to feature branch
git switch feature-branch

# Create profile.txt
echo "My profile details" > profile.txt

# Stage and commit
git add profile.txt
git commit -m "Add user profile file"

# Switch to master
git switch master

# Display tracked files
git ls-files

# Merge with custom message
git merge feature-branch -m "Merge feature-branch into master: add user profile"

# Verify merged files
git ls-files

# Push changes
git push origin master
```

### Important Command

```bash
git merge feature-branch -m "Custom merge message"
```

This merges the specified branch into the current branch with a custom commit message.

---

# 7. Git Tags and Releases

**Objective:** Create lightweight and annotated tags and push them to GitHub.

### Commands

```bash
# Create files
echo "Semester subjects" > f1.txt
echo "My profile" > f2.txt
echo "Project details" > f3.txt

# Stage and commit
git add .
git commit -m "Add three files"

# Push changes
git push origin master

# Create lightweight tags
git tag v1.0
git tag v2.0

# Push all tags
git push origin --tags

# Display tags
git tag

# View tag details
git show v1.0

# Create annotated tag
git tag -a v3.0 -m "Version 3.0 release"

# Push annotated tag
git push origin v3.0

# Delete lightweight tag
git tag -d v1.0

# Recreate as annotated tag
git tag -a v1.0 -m "Version 1.0 release"

#update normal tag to anotated tag
git tag -f -a v1.0 -m "changing normal to anontated"

#pushing changed tag
git push origin v1.0 force

# Push updated tag
git push origin v1.0 --force

# Check tag types
git cat-file -t v1.0
git cat-file -t v2.0
git cat-file -t v3.0

# Delete tag
git tag -d v2.0
```

### Important Tag Commands

| Command | Description |
|---|---|
| `git tag v1.0` | Creates a lightweight tag. |
| `git tag -a v1.0 -m "message"` | Creates an annotated tag. |
| `git tag` | Lists all tags. |
| `git show v1.0` | Displays tag details. |
| `git tag -d v1.0` | Deletes a local tag. |
| `git push origin --tags` | Pushes all local tags. |
| `git cat-file -t v1.0` | Identifies the tag object type. |

**Difference:**

- Lightweight tag: Direct reference to a commit.
- Annotated tag: Contains additional information such as tagger, date, and message.

---

# 8. Cherry-Pick Operations

**Objective:** Apply selected commits from one branch to another branch.

### Important Command

```bash
git cherry-pick <commit-id>
```

### Cherry-Picking a Range of Commits

```bash
git cherry-pick <start-commit>^..<end-commit>
```

This applies a range of commits, including both the starting and ending commits.

### Copying Selected Files Between Branches

To copy selected files from another branch without cherry-picking commits:

```bash
# Switch to master
git switch master

# Copy selected files from br
git restore --source=br -- bf1 bf3 bf6

# Stage and commit
git add .
git commit -m "Copy selected branch files"
```

To copy files from master to another branch:

```bash
# Switch to br
git switch br

# Copy selected files from master
git restore --source=master -- mf2 mf3 mf5

# Stage and commit
git add .
git commit -m "Copy selected master files"
```

### Explanation

- `git cherry-pick` applies existing commits to the current branch.
- `git restore --source` retrieves selected file contents from another branch.
- Cherry-picking operates on commits, whereas `git restore` can be used to copy individual files.

---

# 9. Analysing Git History

**Objective:** View commit history, graph, full commit hash, author, date, and commit message.

### Commands

```bash
# Display commit history
git log --oneline

# Display commit history with graph
git log --oneline --graph

# Display history of a particular branch
git log br --oneline --graph

# Display master history
git log master --oneline --graph

# Merge branch into master
git switch master
git merge br

# Merge master into branch
git switch br
git merge master

# Display complete commit information
git log --format=fuller

# Display complete commit hash
git rev-parse <commit-id>

# Display details of a particular commit
git show <commit-id>
```

### Explanation

| Command | Description |
|---|---|
| `git log` | Displays commit history. |
| `git log --oneline` | Displays compact commit history. |
| `git log --graph` | Displays graphical commit history. |
| `git log --format=fuller` | Displays detailed commit information. |
| `git rev-parse` | Displays the complete commit hash. |
| `git show` | Displays details of a particular commit. |

---

# 10. Filtering Commits by Author and Date

**Objective:** Display commits made by a particular author within a specified date range.

### Main Command

```bash
git log --author="John Doe" --since="2025-01-01" --until="2025-12-31"
```

### Practical Commands

```bash
# Get configured username
git config user.name

# Display commits by author
git log --author="Your Name"

# Display commits within date range
git log --since="2026-12-15" --until="2026-12-17"

# Display commits by author within date range
git log --author="Your Name" --since="2026-12-15" --until="2026-12-17"
```

### Explanation

- `--author` filters commits by author name.
- `--since` specifies the starting date.
- `--until` specifies the ending date.

---

# 11. Displaying Last Five Commits

**Objective:** Display the last five commits in the repository history.

### Commands

```bash
# Display complete history
git log --oneline

# Display last five commits
git log -5 --oneline

# Display last five commits with graph
git log -5 --oneline --graph

# Display last five commits with details
git log -5
```

### Explanation

- `-5` limits the output to five commits.
- `--oneline` displays commits in compact format.
- `--graph` displays the commit history graph.

---

# 12. Reverting and Modifying Commits

**Objective:** Undo changes introduced by a commit and modify an existing commit message.

### A. Reverting a Commit

```bash
# Display commit history
git log --oneline

# Revert a particular commit
git revert <commit-id>
```

**Explanation:** `git revert` creates a new commit that reverses the changes introduced by the specified commit without deleting the original commit from history.

### B. Changing the Latest Commit Message

```bash
git commit --amend -m "Updated commit message"
```

**Explanation:** Modifies the message of the latest commit.

### C. Changing an Older Commit Message

```bash
# Start interactive rebase
git rebase -i HEAD~3
```

Change `pick` to `reword` beside the commit whose message needs to be changed. Save and close the editor, then enter the new commit message.

---

# Important Git Commands – Quick Reference

| Command | Purpose |
|---|---|
| `git init` | Initialize repository |
| `git config` | Configure Git settings |
| `git status` | Check working tree |
| `git add .` | Stage all changes |
| `git commit -m "msg"` | Save changes |
| `git log --oneline` | View commit history |
| `git branch` | List branches |
| `git branch name` | Create branch |
| `git switch name` | Switch branch |
| `git switch -c name` | Create and switch branch |
| `git merge name` | Merge branches |
| `git stash` | Temporarily save changes |
| `git stash apply` | Restore stashed changes |
| `git clone URL` | Clone repository |
| `git fetch` | Download remote changes |
| `git pull` | Fetch and integrate changes |
| `git push` | Upload commits |
| `git rebase` | Reapply commits |
| `git cherry-pick ID` | Apply selected commit |
| `git tag` | Create or list tags |
| `git revert ID` | Reverse a commit |
| `git show ID` | View commit details |
| `git ls-files` | List tracked files |
| `git commit --amend` | Modify latest commit |
| `git rev-parse ID` | Get full commit hash |

---

## Git Workflow

The basic Git workflow consists of three important stages:

1. **Working Directory:** Create or modify files.
2. **Staging Area:** Add changes using `git add`.
3. **Repository:** Save changes permanently using `git commit`.

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
Remote Repository (GitHub)
```

---

## Important Notes

- Replace `USERNAME` with your GitHub username.
- Replace `Your Name` and `yourmail@gmail.com` with your Git identity.
- Ensure you are working on the correct branch before merging or pushing.
- Check repository status using `git status`.
- Use `git log --oneline` to verify commits.
- If your repository uses `main` instead of `master`, replace `master` with `main` in the commands.

---

## Conclusion

These 12 experiments cover the fundamental and advanced operations of Git, including repository management, branching, merging, remote collaboration, tagging, cherry-picking, and commit history management.

This repository serves as a practical reference for learning Git commands and preparing for Git laboratory examinations.

**Technology:** Git | Git Bash | GitHub

**Purpose:** Academic Practical Lab Reference
