# Undoing Changes: Interview Questions and Answers

## 1. Difference between `git reset` and `git revert`
- **`git reset`**: Moves the branch pointer backward. It effectively deletes commits from the branch history (can be dangerous if those commits were pushed).
- **`git revert`**: Creates a **new commit** that does the exact opposite of a previous commit. It's safe for public branches because it doesn't change history.

## 2. What are the different types of `git reset`?
- **`--soft`**: Moves HEAD. Staging area and working directory are untouched (changes remain staged).
- **`--mixed` (Default)**: Moves HEAD and updates the Staging area. Working directory is untouched (changes become unstaged).
- **`--hard`**: Moves HEAD, updates Staging area, and updates Working directory. **All uncommitted changes are lost.**

## 3. What does `git checkout` do?
Traditionally used for:
- Switching branches: `git checkout branch-name`
- Restoring files: `git checkout -- file.txt`
*Note: In newer Git versions, these are split into `git switch` and `git restore`.*

## 4. How do you undo the last commit?
- If you want to keep the changes in staging: `git reset --soft HEAD~1`
- If you want to unstage everything: `git reset HEAD~1`
- If you want to wipe it out: `git reset --hard HEAD~1`

## 5. How do you undo a pushed commit?
**Never use `reset` on a pushed commit** (it breaks other people's history). Use `git revert <commit-hash>`. This adds a new commit that undoes the changes.

## 6. How do you remove a file from staging?
`git reset HEAD <file>` or (modern) `git restore --staged <file>`

## 7. How do you revert multiple commits?
You can revert a range of commits:
`git revert <oldest-commit-hash>..<newest-commit-hash>`

## 8. How do you recover deleted commits?
Use `git reflog` to find the hash of the lost commit, and then:
`git checkout <commit-hash>`
*Git keeps track of every time HEAD moved, even if you deleted the branch or reset history.*

***

## 💡 Pro Tip: `git restore` vs `git checkout`
Since Git 2.23, `git restore` is the dedicated command for undoing changes in files, while `git switch` handles branch changes. This was done to make the commands more intuitive than the overloaded `checkout`.
