# Branching and Merging: Interview Questions and Answers

## 1. What is Branching in Git?
Branching means you diverge from the main line of development and continue to do work without messing with that main line. In Git, a branch is simply a lightweight movable pointer to one of these commits.

## 2. Why do we use branches?
- **Isolation**: Work on features or bug fixes without affecting the stable code (`main`/`master`).
- **Parallelism**: Multiple team members can work on different things simultaneously.
- **Experimental**: You can try out new ideas and delete the branch if they don't work.

## 3. How do you create a branch?
- Create only: `git branch <branch-name>`
- Create and switch: `git checkout -b <branch-name>` or `git switch -c <branch-name>`

## 4. How do you switch between branches?
- `git checkout <branch-name>`
- `git switch <branch-name>` (modern recommended command)

## 5. Difference between `git merge` and `git rebase`
- **`git merge`**: Creates a new "merge commit" that ties the history of both branches together. It preserves the chronological order and the factual history of what happened.
- **`git rebase`**: Moves the entire feature branch so it begins on the tip of the `main` branch. It rewrites history to create a clean, linear sequence of commits.

## 6. What is Fast-Forward Merge?
A fast-forward merge occurs when there is a linear path from the current branch tip to the target branch tip. Git simply moves the pointer forward without creating a new merge commit.

## 7. What is a Merge Conflict?
A merge conflict occurs when Git cannot automatically determine which changes to keep. This usually happens when the same line in the same file is modified differently in two branches, or one branch deletes a file that another branch modified.

## 8. How do you resolve Merge Conflicts?
1. Open the conflicted files.
2. Look for conflict markers: `<<<<<<<`, `=======`, and `>>>>>>>`.
3. Manually choose which code to keep (or combine them).
4. Remove the markers.
5. Stage the file (`git add <file>`).
6. Finish the merge/rebase (`git commit` or `git rebase --continue`).

## 9. What happens during a merge internally?
Git looks for three commits:
1. The tip of the branch you are merging into.
2. The tip of the branch you are merging from.
3. The **Common Ancestor** (the point where they diverged).
Git performs a **Three-way Merge** using these three snapshots to create a new one.

## 10. What is the default branch in Git?
Historically it was `master`. However, modern standards (including GitHub) have moved to using `main` as the default branch name.

## 11. How do you delete a branch?
- Local branch: `git branch -d <branch-name>`
- Force delete local: `git branch -D <branch-name>`
- Remote branch: `git push origin --delete <branch-name>`

## 12. What is a remote branch?
A remote branch is a reference to the state of branches on your remote repositories (like GitHub). They are local copies of the branches on the server.

## 13. Difference between Local Branch vs. Remote Branch
- **Local Branch**: Exists only on your computer. You can commit to it freely.
- **Remote Tracking Branch**: A local read-only reference to a branch on the remote server (e.g., `origin/feature-x`). It only updates when you run `fetch` or `pull`.
- **Remote Branch**: The actual branch existing on the server (like GitHub).

***

## 💡 Advanced Tip: Squash Merging
When merging a Pull Request, you often see the "Squash and Merge" option. This takes all commits from a feature branch and combines them into a single commit on the `main` branch. It keeps history very clean but loses the granular detail of the original work.
