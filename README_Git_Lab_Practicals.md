# Git & GitHub Lab Practical – Command Reference

A practical command guide prepared from the **12 experiments and Introduction notes** supplied for the lab. The commands below follow the terminology and command patterns used in those notes. Use Git Bash for the practicals.

> **Before starting:** Replace sample names, email addresses, repository URLs, and commit IDs with your own values. Your branch may be named `master` or `main`; use the name shown by `git branch` consistently.

## Contents

1. [Introduction – Git Bash setup](#introduction--git-bash-setup)
2. [Experiment 1 – Basic setup and new repository](#experiment-1--basic-setup-and-creation-of-a-new-repository)
3. [Experiment 2 – Creating and managing branches](#experiment-2--creating-and-managing-branches)
4. [Experiment 3 – Git stash](#experiment-3--git-stash)
5. [Experiment 4 – Clone and push to GitHub](#experiment-4--collaboration-and-remote-repositories)
6. [Experiment 5 – Fetch, pull and rebase](#experiment-5--fetch-pull-and-rebase)
7. [Experiment 6 – Merge with a custom message](#experiment-6--merge-with-a-custom-commit-message)
8. [Experiment 7 – Git tags](#experiment-7--git-tags-and-releases)
9. [Experiment 8 – Cherry-pick commits](#experiment-8--cherry-pick-commits)
10. [Experiment 9 – View commit details and merge branches](#experiment-9--view-commit-details-and-merge-branches)
11. [Experiment 10 – Filter commits by author and date](#experiment-10--filter-commits-by-author-and-date)
12. [Experiment 11 – Display the last five commits](#experiment-11--display-the-last-five-commits)
13. [Experiment 12 – Revert and change commit message](#experiment-12--revert-and-change-commit-message)
14. [Quick revision table](#quick-revision-table)

---

## Introduction – Git Bash setup

### Move to the D: drive and create the main folder

```bash
cd /d
mkdir 4jn25is
cd 4jn25is
```

### Initialize Git and configure user details

```bash
git init
git config user.name "Your Name"
git config user.email "yourmail@gmail.com"
```

### Check configured username and email

```bash
git config user.name
git config user.email
```

**Meaning:** `cd` changes directory, `mkdir` creates a folder, `git init` initializes a repository, and `git config` sets or displays Git identity.

---

## Experiment 1 – Basic Setup and Creation of a New Repository

**Aim:** Create a repository, create `README.md`, stage it and commit it.

```bash
# Create and enter the experiment folder
mkdir expt1
cd expt1

# Initialize repository
git init

# Configure identity for this repository
git config user.name "Your Name"
git config user.email "yourmail@gmail.com"

# Create README.md
echo > README.md

# Open and edit the file
nano README.md

# Display file contents
cat README.md

# Check repository status
git status

# Stage the file
git add README.md

# Commit
git commit -m "Contents updated successfully"

# Check status after commit
git status
```

Enter the required details in `README.md`:

```text
Name:
USN:
Semester:
Section:
Subject name:
Subject code:
Academic year:
Department:
College:
Place:
Mobile no.:
Email ID:
```

**Nano keys used in the experiment:** `Ctrl + O` to save, press `Enter` to confirm the filename, and `Ctrl + X` to exit.

If Git reports that a directory is an unsafe repository, the notes mention marking it as safe with:

```bash
git config --global --add safe.directory '*'
```

Use this only if the unsafe-directory message appears.

---

## Experiment 2 – Creating and Managing Branches

**Aim:** Create `feature-branch`, work in it, switch to `master`, and merge the feature branch.

```bash
# Create and enter experiment folder
mkdir expt2
cd expt2

# Initialize repository
git init

# Create a file in master
nano f1.txt

# Stage and commit the file
git add f1.txt
git commit -m "f1 is saved in master"

# Check current branch and available branches
git branch

# Create feature branch
git branch feature-branch

# List branches
git branch

# Switch to feature branch
git checkout feature-branch

# List tracked files
git ls-files

# Create README.md in feature-branch
nano README.md

# Stage and commit changes
git add README.md
git commit -m "text file newbranch.txt is saved"

# Check status
git status

# Switch back to master
git checkout master

# View README.md in master
cat README.md

# Merge feature branch into master
git merge feature-branch

# Check the updated file
cat README.md
```

**Important observation:** A file committed before creating a branch is also present in the new branch. Changes committed only in `feature-branch` do not appear in `master` until the branches are merged.

---

## Experiment 3 – Git Stash

**Aim:** Save unfinished changes, switch branches, and apply the stashed changes.

```bash
# Create and enter experiment folder
mkdir expt3
cd expt3

# Initialize repository
git init

# Create and edit file
echo > file.txt
nano file.txt

# Check status
git status

# Stage and commit the file
git add file.txt
git commit -m "save the file.txt"

# Modify the file again
nano file.txt

# Save changes with a message
git stash push -m "file.txt work in progress"

# Check saved stash
git stash list

# Create and switch to a new branch
git switch -c newbranch

# Apply saved changes (stash remains in the list)
git stash apply

# Check the restored changes
git status

# Remove a stash when it is no longer required
git stash drop
```

The notes also show these branch commands:

```bash
git branch newbranch
git checkout newbranch
```

**Stash commands to remember:**

| Command | Use |
|---|---|
| `git stash push -m "message"` | Save current uncommitted changes with a message |
| `git stash list` | Display saved stashes |
| `git stash apply` | Restore changes and keep the stash |
| `git stash pop` | Restore changes and remove the applied stash |
| `git stash drop` | Remove a stash |

---

## Experiment 4 – Collaboration and Remote Repositories

**Aim:** Clone a GitHub repository, create a file, commit it and push it to GitHub.

First create a repository on GitHub and copy its HTTPS URL.

```bash
# Move to D: drive and create a working folder
cd /d
cd 4jn25is000
mkdir gitcln
cd gitcln

# Clone the GitHub repository
git clone https://github.com/USERNAME/expt4.git

# Enter the cloned repository
cd expt4

# Create a file
nano f.txt

# Stage and commit
git add f.txt
git commit -m "file f.txt is saved"

# Push to GitHub (main branch example)
git push -u origin main

# View remote repository address
git remote -v

# Get changes made on GitHub
git pull origin main
```

If the repository uses `master`, use `master` instead of `main`.

**GitHub authentication:** When Git asks for a password over HTTPS, use the authentication method/token configured for your GitHub account. Do not publish or share your token.

---

## Experiment 5 – Fetch, Pull and Rebase

**Aim:** Get the latest remote changes and update the local branch.

Create the `expt5` repository on GitHub, copy its HTTPS URL, and clone it.

```bash
# Move to the working folder
cd /d/4jn25is000/gitcln

# Clone repository
git clone https://github.com/USERNAME/expt5.git

# Enter repository
cd expt5

# Create and edit p1.txt
nano p1.txt

# Stage and commit
git add p1.txt
git commit -m "p1 is saved"

# Push local commit
git push -u origin main
```

After editing and committing `p1.txt` on GitHub, get the remote changes:

```bash
git pull origin main
```

The experiment aim also covers fetching and rebasing:

```bash
git fetch origin
git rebase origin/main
```

After resolving any conflict and completing the update, push:

```bash
git push origin main
```

If the branch in your repository is `master`, replace `main` with `master`.

---

## Experiment 6 – Merge with a Custom Commit Message

**Aim:** Merge `feature-login` into `master` with a custom merge commit message.

Create the `expt6` repository on GitHub and clone it.

```bash
# Go to the cloning folder
cd /d/4jn25is000/gitcln

# Clone and enter repository
git clone https://github.com/USERNAME/expt6.git
cd expt6

# Create file in main/master
echo "welcome jnnce" > f.txt
git add f.txt
git commit -m "f.txt is saved"

# Create feature-login branch
git branch feature-login

# List branches
git branch

# Switch to feature-login
git checkout feature-login

# Create another file
echo "welcome new branch" > p.txt
git add p.txt
git commit -m "p.txt is saved"

# Switch to main/master
git checkout main

# Merge feature-login into main/master with a custom message
git merge --no-ff feature-login -m "feature-login is merged with master"

# Push merged changes
git push origin main
```

To check branches already merged and not yet merged with `master`:

```bash
git branch --merged master
git branch --no-merged master
```

**Note:** If your default branch is `master`, use `git checkout master` and push with `git push origin master`. The merge command must be run while you are on the branch receiving the merge.

---

## Experiment 7 – Git Tags and Releases

**Aim:** Create lightweight and annotated tags and push them to GitHub.

Create and clone the `expt7` repository, then enter it.

```bash
# Create files
echo "add tag1" > f1.txt
git add f1.txt
git commit -m "f1 is saved"

echo "add tag2" > f2.txt
git add f2.txt
git commit -m "f2 is saved"

# Push commits
git push -u origin main

# View commit history
git log

# View compact commit history
git log --oneline
```

### Lightweight tags

```bash
# Tag the latest commit
git tag v1.0

# Tag a particular commit (use the commit ID for f1.txt)
git tag v2.0 COMMIT_ID

# List tags
git tag

# Push tags to GitHub
git push origin --tags
```

A tag refers to a **commit**, not directly to a file. To tag the commit that added a particular file, use that commit's ID.

### Annotated tag

```bash
# Create f3.txt and commit it
echo "add tag3" > f3.txt
git add f3.txt
git commit -m "f3 is saved"

# Create annotated tag
git tag -a v3.0 -m "annotated tag"

# Push annotated tag
git push origin v3.0
```

### View and identify tags

```bash
# Show tag details
git show v1.0

# List tags
git tag

# Check whether a tag is annotated or lightweight
git cat-file -t v1.0
git cat-file -t v3.0
```

Output meaning:

- `commit` = lightweight tag
- `tag` = annotated tag

### Change or delete a tag

```bash
# Delete local tag
git tag -d v1.0

# Delete remote tag
git push origin --delete v1.0

# Recreate the tag as annotated
git tag -a v1.0 -m "annotated v1.0"

# Push the tag
git push origin v1.0
```

---

## Experiment 8 – Cherry-Pick Commits

**Aim:** Cherry-pick a range of commits from a source branch to the current branch.

The experiment creates separate files in `master` and branch `nbr`, then selects commits from one branch to apply to the other.

### Create the repository and initial master commit

```bash
# Create and enter repository
mkdir expt8
cd expt8
git init

# Create a file in master
echo "remove" > remm.txt
git add remm.txt
git commit -m "remove the file in master"
```

### Create branch and commit a file

```bash
# Create and switch to nbr
git branch nbr
git checkout nbr

# Create branch file
echo "remove" > remb.txt
git add remb.txt
git commit -m "remb is saved in branch"
```

### Remove files to separate the branches

```bash
# Remove files in nbr
rm remm.txt
git add remm.txt
git commit -m "remm is removed from branch"

rm remb.txt
git add remb.txt
git commit -m "remb is removed from branch"

# Switch to master and remove remm.txt
git checkout master
rm remm.txt
git add remm.txt
git commit -m "remm is removed from master"
```

### Create multiple files

Create and commit `m1.txt` to `m12.txt` in `master`. Then switch to `nbr` and create and commit `b1.txt` to `b12.txt`.

Example file creation pattern:

```bash
echo "file content" > m1.txt
git add m1.txt
git commit -m "m1 saved in master"
```

Repeat the same pattern for the required files. In `nbr`, use the `b` filenames and suitable commit messages.

### Cherry-pick a range of commits

```bash
# View commit IDs
git log --oneline

# Switch to the branch receiving the commits
git checkout master

# Range EXCLUDING the starting commit
git cherry-pick START_COMMIT..END_COMMIT

# Range INCLUDING the starting commit
git cherry-pick START_COMMIT^..END_COMMIT
```

The experiment demonstrates an exclusive range and an inclusive range. Use the actual commit IDs for the required `b` files.

### If cherry-pick has a problem

```bash
# Cancel the cherry-pick operation
git cherry-pick --abort

# Skip the current problematic commit
git cherry-pick --skip
```

---

## Experiment 9 – View Commit Details and Merge Branches

**Aim:** Given a commit ID, display its author, date, commit message and details.

Create the `expt9` repository and perform the file and branch operations from the experiment.

```bash
# Create and enter repository
mkdir expt9
cd expt9
git init

# Create initial file in master
echo "remove" > remm.txt
git add remm.txt
git commit -m "remm is to remove"

# Create branch
git branch br

# Switch to br and delete remm.txt
git checkout br
rm remm.txt
git add remm.txt
git commit -m "remm is deleted in branch"

# Switch to master and delete remm.txt
git checkout master
rm remm.txt
git add remm.txt
git commit -m "remm is deleted in master"

# Create m1.txt and m2.txt in master
echo "master file 1" > m1.txt
git add m1.txt
git commit -m "m1 saved in master"

echo "master file 2" > m2.txt
git add m2.txt
git commit -m "m2 saved in master"

# Switch to br and create b1.txt and b2.txt
git checkout br

echo "branch file 1" > b1.txt
git add b1.txt
git commit -m "b1 saved in branch"

echo "branch file 2" > b2.txt
git add b2.txt
git commit -m "b2 saved in branch"
```

### Merge branches as shown in the experiment

```bash
# Switch to master and merge br with a merge commit
git checkout master
git merge --no-ff br -m "master is merged with branch br"

# View graph
git log --oneline --decorate --graph

# Switch to br and merge master
git checkout br
git merge --no-ff master -m "branch br is merged with master"

# View graph
git log --oneline --decorate --graph
```

### View commit hash and details

```bash
# View short commit history
git log --oneline

# Get full hash from a commit ID
git rev-parse COMMIT_ID

# Display full details of a commit
git show COMMIT_ID
```

`git show COMMIT_ID` displays the commit details, including author, date, message and changes.

---

## Experiment 10 – Filter Commits by Author and Date

**Aim:** Display commits made by a specified author between two dates.

```bash
# Display configured Git username
git config --global user.name

# Display commits by author within the given date range
git log --author="John Doe" --since="2025-01-01" --until="2025-12-31"

# Compact one-line output (as shown in the experiment)
git log --author="John Doe" --since="2025-01-01" --until="2025-12-31" --oneline
```

Use the author name and dates required by the question. The experiment notes also demonstrate:

```bash
git log --author="Jhon Deo" --since="2026-11-20" --until="2026-11-23" --oneline
```

---

## Experiment 11 – Display the Last Five Commits

**Aim:** Display the last five commits in repository history.

```bash
# Last five commits
git log -n 5

# Compact single-line view
git log -n 5 --oneline

# Graphical view showing branch splits and merges
git log --oneline --decorate --graph -n 5
```

---

## Experiment 12 – Revert and Change Commit Message

**Aim:** Undo changes introduced by a specified commit and change a commit message.

### Create repository and files

```bash
# Create and enter repository
mkdir expt12
cd expt12

# Initialize Git
git init

# Configure user details
git config user.name "Your Name"
git config user.email "yourmail@gmail.com"

# Create files
echo "file 1" > f1.txt
echo "file 2" > f2.txt
echo "file 3" > f3.txt

# Check status and tracked files
git status
git add .
git ls-files

# Commit files
git commit -m "files are saved"

# View commit history
git log --oneline
```

### Revert a commit

```bash
# View commit IDs
git log --oneline

# Undo changes introduced by a particular commit
git revert COMMIT_ID

# Check updated history
git log --oneline
```

`git revert` creates a new commit that reverses the changes introduced by the selected commit.

### Change the latest commit message

```bash
git commit --amend -m "New commit message"
```

---

## Quick Revision Table

| Command | What it does |
|---|---|
| `cd /d` | Move to D: drive in Git Bash |
| `mkdir folder` | Create a folder |
| `cd folder` | Enter a folder |
| `nano filename` | Open or create a file in Nano |
| `cat filename` | Display file contents |
| `echo text > file` | Create a file with text |
| `git init` | Initialize a repository |
| `git config user.name "Name"` | Set Git username |
| `git config user.email "email"` | Set Git email |
| `git status` | Check repository status |
| `git add filename` | Stage a file |
| `git add .` | Stage all changes |
| `git commit -m "message"` | Commit staged changes |
| `git branch` | List branches |
| `git branch name` | Create a branch |
| `git checkout name` | Switch branch |
| `git switch -c name` | Create and switch branch |
| `git merge name` | Merge a branch into current branch |
| `git ls-files` | List tracked files |
| `git stash push -m "message"` | Save unfinished changes |
| `git stash list` | List saved stashes |
| `git stash apply` | Apply stash and keep it |
| `git stash pop` | Apply stash and remove it |
| `git stash drop` | Delete a stash |
| `git clone URL` | Clone remote repository |
| `git remote -v` | Display remote URLs |
| `git push -u origin main` | Push and set upstream |
| `git pull origin main` | Get and integrate remote changes |
| `git fetch origin` | Download remote changes |
| `git rebase origin/main` | Rebase onto remote branch |
| `git branch --merged master` | List branches merged into master |
| `git branch --no-merged master` | List branches not merged into master |
| `git tag v1.0` | Create lightweight tag |
| `git tag -a v1.0 -m "message"` | Create annotated tag |
| `git show v1.0` | Show tag or commit details |
| `git cat-file -t v1.0` | Identify tag type |
| `git push origin --tags` | Push tags |
| `git push origin --delete v1.0` | Delete remote tag |
| `git cherry-pick ID` | Apply a selected commit |
| `git cherry-pick A..B` | Cherry-pick range excluding A |
| `git cherry-pick A^..B` | Cherry-pick range including A |
| `git cherry-pick --abort` | Cancel cherry-pick |
| `git cherry-pick --skip` | Skip current cherry-pick commit |
| `git log --oneline` | Compact commit history |
| `git log --oneline --decorate --graph` | Commit graph |
| `git log -n 5` | Last five commits |
| `git rev-parse ID` | Get full commit hash |
| `git show ID` | Show commit details |
| `git log --author="Name" --since="date" --until="date"` | Filter commits by author and date |
| `git revert ID` | Reverse a commit |
| `git commit --amend -m "message"` | Change latest commit message |

---

## Practical reminders

1. Run `git status` to check the repository before staging or committing.
2. Use `git branch` to confirm the current branch. The `*` marks the active branch.
3. Run merge commands from the branch that should receive the changes.
4. A commit ID shown by `git log --oneline` can be used in commands that ask for a commit ID.
5. Use `main` or `master` according to the branch name in your own repository.
6. For GitHub operations, use your own repository's HTTPS URL.
7. Never paste a GitHub personal access token into a public README or share it.

**Prepared from the supplied Git lab experiment notes for practical revision.**
