# Real-World Scenario Questions: Interview Questions and Answers

## 1. You committed sensitive data. What do you do?
1. **Rotate the secret immediately**: Assume it is compromised.
2. **Remove the file from history**: Use `git filter-repo` (recommended) or BFG Repo-Cleaner to completely wipe the file from all commits.
3. **Force push** the cleaned history to remote.
4. Notify your security team.

## 2. You pushed to the wrong branch. How do you fix it?
1. Find the commit you want to move.
2. Switch to the correct branch and `cherry-pick` it.
3. Switch back to the wrong branch and `revert` the commit (or `reset` and force-push if you are the only one on that branch).

## 3. Two developers modified the same file. What happens?
If they modified different lines, Git will usually merge them automatically. If they modified the **same lines**, a **Merge Conflict** occurs when the second developer tries to merge or pull the first developer's changes.

## 4. How do you resolve a merge conflict?
1. Identify the files with conflicts (`git status`).
2. Open the files and look for the `<<<<<<<`, `=======`, `>>>>>>>` markers.
3. Decide which version to keep or create a hybrid.
4. Remove the markers and save.
5. `git add <file>` and `git commit`.

## 5. How do you revert a production release?
1. Identify the commit hash of the last "known good" state.
2. Run `git revert <bad-commit-1> <bad-commit-2> ...` (this creates new "undo" commits).
3. Push the revert commits.
4. This ensures the history remains linear and safe.

## 6. Your commit history is messy. How do you clean it?
Use **Interactive Rebase**: `git rebase -i HEAD~N` (where N is the number of commits to review). You can then "squash" small fix commits into larger feature commits or "reword" bad messages.

## 7. How do you move commits to another branch?
1. Note the commit hashes.
2. Switch to the target branch.
3. `git cherry-pick <hash1> <hash2>`.
4. (Optional) Remove them from the original branch using `git reset`.

## 8. How do you recover lost commits?
Use `git reflog`. It shows a history of where HEAD has been. Find the hash of the commit you "lost" (e.g., after a hard reset) and `git checkout <hash>` to bring it back.

***

## 💡 Common Follow-up: "Should I force-push?"
Only force-push (`git push --force`) on **your own private feature branch**. Never force-push to shared branches like `main` or `develop` as it will break the local history for everyone else on the team.
