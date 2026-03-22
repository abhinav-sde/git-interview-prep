# Git Staging & History: Interview Questions and Answers

## 1. What is the Staging Area workflow?
The staging area (index) acts as a buffer between your working directory and your repository. The workflow is:
1. **Edit** files in your working directory.
2. **Stage** specific changes using `git add`.
3. **Commit** those staged changes as a snapshot.

## 2. What is `git diff`?
It shows the difference between various states of your files (working directory, index, commits). It uses the `diff` utility to show line-by-line changes.

## 3. Difference between `git diff` and `git diff --staged`
- **`git diff`**: Shows changes in the working directory that have **not yet been staged**.
- **`git diff --staged`**: Shows changes that **are staged** and will go into the next commit.

## 4. What is `git blame`?
It shows which user was the last to modify each line of a file. It's useful for finding who to ask about a specific piece of code.
`git blame <file>`

## 5. What is `git show`?
It displays details about a specific Git object:
- For a **commit**, it shows the commit message and the diff.
- For a **tag**, it shows the tagger and the message.

## 6. What is `git reflog`?
`reflog` (Reference Log) tracks every time a reference (like HEAD) is updated. This is a local history of all your actions, even those that deleted commits or branches. It's the ultimate "safety net" for recovering lost work.

## 7. How does Git track file changes?
Git does not store "deltas" (differences between files). Instead, it stores **snapshots**. When you commit, Git takes a snapshot of what all your files look like at that moment and stores a reference to that snapshot. If a file hasn't changed, Git simply links to the previous identical file.

## 8. What is Commit Hash (SHA)?
Git identifies every commit by a 40-character checksum string created using the SHA-1 algorithm. This hash is calculated based on the contents of the files, the directory structure, and the commit metadata (date, author, parent). This ensures **data integrity**.

***

## 💡 Advanced Tip: Dangling Commits
A dangling commit is a commit that is not reachable from any branch or tag. This usually happens after a rebase or a hard reset. Git's Garbage Collector (`git gc`) will eventually delete these, but you can find them using `git fsck`.
