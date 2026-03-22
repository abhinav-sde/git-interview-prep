# Rebasing Concepts: Interview Questions and Answers

## 1. What is Rebasing?
Rebasing is the process of moving or combining a sequence of commits to a new base commit. From a content perspective, rebasing is changing the ancestor of a branch.

## 2. Difference between Merge vs. Rebase
- **Merge**: Creates a new commit that joins the histories of both branches. It's non-destructive and preserves the exact history.
- **Rebase**: Re-writes the project history by creating brand new commits for each commit in the original branch. It results in a much cleaner, linear project history.

## 3. What is Interactive Rebase?
Interactive rebase (`git rebase -i`) gives you the opportunity to alter commits as they are moved to the new base. You can:
- **Edit** commit messages.
- **Squash** multiple commits into one.
- **Drop** commits.
- **Reorder** commits.

## 4. How do you squash commits?
During an interactive rebase, you can change the command from `pick` to `squash` (or `s`) for the commits you want to combine into the one above them.

## 5. What is `git rebase --continue`?
If a conflict occurs during a rebase, Git will stop. After you resolve the conflict and stage the files, you run `git rebase --continue` to proceed with the next commit in the sequence.

## 6. When should you avoid rebasing?
**Never rebase commits that exist outside your local repository and that people may have based work on.** If you rewrite history that others have already pulled, you will cause massive merge conflicts for your teammates.

## 7. Why is rebasing public branches dangerous?
Because it replaces old commits with new ones that look the same but have different hashes. If a teammate has already based their work on the "old" commits, their Git will think your branch history has diverged wildly, leading to complex and messy "duplicate" commit scenarios.

***

## 💡 Advanced Tip: `git rerere`
`rerere` stands for "Reuse Recorded Resolution". When enabled, Git records how you resolved a merge conflict. If it sees the same conflict again (common in long rebases or feature branches), it will automatically apply your previous resolution.
