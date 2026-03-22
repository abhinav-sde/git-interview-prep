# Advanced Git Commands: Interview Questions and Answers

## 1. What is `git stash`?
`git stash` temporarily shelves (or "stashes") changes you've made to your working copy so you can work on something else, and then come back and re-apply them later.

## 2. When would you use stash?
- You're in the middle of a feature but need to switch branches to fix an urgent bug.
- You want to pull changes from remote but have local conflicts.
- You want to test something without committing it.

## 3. How do you list stashes?
`git stash list`

## 4. Difference between `git stash apply` and `git stash pop`
- **`git stash apply`**: Re-applies the stashed changes but **leaves them in the stash list**.
- **`git stash pop`**: Re-applies the stashed changes and **removes them from the stash list**.

## 5. What is `git cherry-pick`?
It allows you to pick a specific commit from one branch and apply it to another. This is useful when you want a specific fix from a development branch in your production branch without merging the whole branch.

## 6. What is `git bisect`?
A binary search tool used to find which commit introduced a bug. You tell it a "good" commit and a "bad" commit, and it will check out versions in between for you to test.

## 7. What is `git clean`?
It removes untracked files from the working directory.
- `git clean -n`: Dry run (shows what will be deleted).
- `git clean -f`: Force delete untracked files.

## 8. What is `git tag`?
Tags are pointers to specific points in Git history. They are usually used to mark release points (e.g., `v1.0`, `v2.0`).

## 9. Difference between Lightweight Tag and Annotated Tag
- **Lightweight**: Just a pointer to a specific commit (like a branch that doesn't move).
- **Annotated**: Stored as a full object in the Git database. It includes the tagger name, email, date, and a message. **Recommended for releases.**

## 10. What is `git archive`?
It creates a zip or tar file of a specific branch's current state, excluding the `.git` directory and metadata.

***

## 💡 Pro Tip: Git Worktree
`git worktree` allows you to have multiple branches checked out at the same time in different directories. This is much faster than stashing and switching if you need to compare two branches side-by-side.
