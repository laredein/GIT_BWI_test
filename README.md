# 🚀 Git Command Reference Guide

A quick-start guide to the most essential Git commands for version control, collaboration, and troubleshooting.

---

## 📦 1. The Basics: Saving & Syncing
Track your local progress and sync it with remote repositories.

* **`git add <file>`**
  * Stages changes for the next commit (moves them from the Working Directory to the Staging Area).
  * *Usage:* `git add index.html` (single file) or `git add .` (all changes).
* **`git commit -m "message"`**
  * Saves your staged snapshot to the local project history.
  * *Usage:* `git commit -m "Add responsive navigation menu"`
* **`git push <remote> <branch>`**
  * Uploads your local commits to the remote server (e.g., GitHub, GitLab).
  * *Usage:* `git push origin main`
* **`git pull`**
  * Fetches and immediately merges changes from the remote server into your current branch.
  * *Usage:* `git pull origin main`

---

## 🔍 2. Inspection & History
Understand the state of your files and the timeline of your project.

* **`git log`**
  * Lists the commit history for the current branch.
  * *Tip:* Use `git log --oneline --graph --all` for a compact, visual tree view of all branches.
* **`git show <commit>`**
  * Displays the detailed content changes (the diff) of a specific commit.
  * *Usage:* `git show a1b2c3d`
* **`git reflog`**
  * The ultimate "undo" history. Shows every action (rebase, reset, commit) you've taken locally, even if a commit isn't attached to a branch anymore.
  * *Usage:* Run `git reflog` to find the ID of an accidentally deleted commit.

---

## 🔀 3. Branching & Combining Work
Manage different versions of your code and integrate them smoothly.

* **`git merge <branch>`**
  * Combines the history of the target branch into your current one. Creates a "merge commit" that ties the two histories together.
  * *Usage:* `git merge feature-login`
* **`git rebase <branch>`**
  * Re-applies your local commits one by one on top of the target branch, creating a clean, linear history without a merge commit.
  * *Usage:* `git rebase main`
* **`git cherry-pick <commit>`**
  * Grabs the changes from a specific commit (usually on another branch) and applies them to your current branch.
  * *Usage:* `git cherry-pick e4f5g6h`

---

## 🛠️ 4. Maintenance & Recovery
Fix mistakes, hunt down bugs, and manage temporary work.

* **`git stash`**
  * Temporarily shelves uncommitted changes so you can work on something else with a clean working directory.
  * *Usage:* `git stash` (to hide) and `git stash pop` (to restore and remove from stash).
* **`git bisect`**
  * Uses binary search to automatically find which specific commit introduced a bug.
  * *Usage:* 1. `git bisect start`
    2. `git bisect bad` (marks current state as broken)
    3. `git bisect good <commit_id>` (marks an older, working commit)
* **`git restore <file>`**
  * Un-stages a file or discards local changes in the working directory to match the last commit.
  * *Usage:* `git restore config.json` (reverts accidental local edits).
* **`git reset <commit>`**
  * Moves the current branch pointer backward to a previous commit.
  * *Usage:* * `git reset --soft HEAD~1` (Undoes the commit, keeps files staged).
    * `git reset --hard HEAD~1` (**Caution:** Deletes the commit and permanently erases the local changes).

---

## 💡 Quick Summary Table

| Action | Command |
| :--- | :--- |
| **Stage Files** | `git add` |
| **Save Snapshot** | `git commit` |
| **Upload Work** | `git push` |
| **Download Work** | `git pull` |
| **View History** | `git log` |
| **Temporary Save** | `git stash` |
| **Undo Changes** | `git restore` / `git reset` |

---

## Usefull Examples

`git branch -r | grep <keyword>` - searches branch having certain keyword in naming(useful to find branch for review) <br>
`git log --oneline --pretty=format:"%h %an %s" -- "filepath"`- history of changes of file <br>
`git log -L :function_name:filename.py --pretty=format:"%h %an %s"`- history of changes of function <br> 
`git merge-base master HEAD` - show the root of your branch <br>
`pre-commit run --all-files` - run pre commit on local changes <br>
`git restore --source master filename.py` - restore file to master version <br>

```bash
# Rebase on latest master/main
git checkout master
git pull --rebase
git checkout <branchname>
git rebase master 
git push --force 