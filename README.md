# Git Interview Questions & Workflow Guide

Welcome to the Git Interview Questions repository. This guide covers version control fundamentals through internals, rebasing, collaboration, and large-repo operations.

## Table of Contents

### 1. Git Basics
- 1.1 [What is Git?](#11-what-is-git)
- 1.2 [Git vs GitHub](#12-git-vs-github)
- 1.3 [Working tree, staging area, and repository](#13-working-tree-staging-area-and-repository)
- 1.4 [What does a commit store?](#14-what-does-a-commit-store)

### 2. Branching & Merging
- 2.1 [What is a branch?](#21-what-is-a-branch)
- 2.2 [Merge vs rebase](#22-merge-vs-rebase)
- 2.3 [What is a fast-forward merge?](#23-what-is-a-fast-forward-merge)
- 2.4 [How do you resolve a merge conflict?](#24-how-do-you-resolve-a-merge-conflict)

### 3. Remotes & Collaboration
- 3.1 [fetch vs pull](#31-fetch-vs-pull)
- 3.2 [What is a pull request?](#32-what-is-a-pull-request)
- 3.3 [Fork vs clone](#33-fork-vs-clone)
- 3.4 [Git Flow vs trunk-based development](#34-git-flow-vs-trunk-based-development)

### 4. Undoing Changes
- 4.1 [reset vs revert](#41-reset-vs-revert)
- 4.2 [checkout vs restore vs switch](#42-checkout-vs-restore-vs-switch)
- 4.3 [What is git stash?](#43-what-is-git-stash)
- 4.4 [What is reflog?](#44-what-is-reflog)

### 5. Internals & Advanced Use
- 5.1 [What are Git objects?](#51-what-are-git-objects)
- 5.2 [What is HEAD?](#52-what-is-head)
- 5.3 [Interactive rebase uses](#53-interactive-rebase-uses)
- 5.4 [How do you handle large repositories?](#54-how-do-you-handle-large-repositories)

### 6. Study Tracks in This Repo
- 6.1 [Topic index](#61-topic-index)

---

## 1. Git Basics

### 1.1 What is Git?
- A distributed version control system. Every clone has the full history.
- You can commit, branch, and inspect history offline.

### 1.2 Git vs GitHub
- **Git**: the local version-control tool.
- **GitHub**: a hosting platform for Git remotes, pull requests, reviews, and CI.

### 1.3 Working tree, staging area, and repository
- **Working tree**: files you edit.
- **Staging area (index)**: snapshot prepared for the next commit.
- **Repository**: committed history in `.git`.

### 1.4 What does a commit store?
- A tree of the project, parent commit(s), author, committer, timestamp, and message.
- The commit hash is derived from that content.

[Back to Top](#table-of-contents)

---

## 2. Branching & Merging

### 2.1 What is a branch?
- A movable pointer to a commit.
- Creating a branch is cheap because Git writes a ref, not a copy of the files.

### 2.2 Merge vs rebase
- **Merge**: creates a merge commit and preserves exact history.
- **Rebase**: replays commits onto a new base and produces a linear history.
- Rebase only local, unpublished commits. Rewriting shared history forces collaborators to recover.

### 2.3 What is a fast-forward merge?
- Happens when the target branch has no unique commits.
- Git just moves the branch pointer forward. No merge commit is required.

### 2.4 How do you resolve a merge conflict?
- Git marks conflicted hunks in the file.
- Edit to the intended result, `git add` the file, then continue the merge or rebase.
- Confirm with tests before committing.

[Back to Top](#table-of-contents)

---

## 3. Remotes & Collaboration

### 3.1 fetch vs pull
- `git fetch` downloads remote commits and updates remote-tracking refs.
- `git pull` is fetch plus merge or rebase into the current branch.

### 3.2 What is a pull request?
- A request to merge one branch into another, with review, discussion, and CI checks.
- Keeps `main` protected while work happens on feature branches.

### 3.3 Fork vs clone
- **Clone**: local copy of a repository you can already access.
- **Fork**: server-side copy under your account, used when you cannot push to the original.

### 3.4 Git Flow vs trunk-based development
- **Git Flow**: long-lived `develop`, `release`, and `hotfix` branches.
- **Trunk-based**: short-lived branches merged frequently into `main`, usually behind feature flags.

[Back to Top](#table-of-contents)

---

## 4. Undoing Changes

### 4.1 reset vs revert
- `git reset` moves the branch pointer. `--soft`, `--mixed`, and `--hard` change staging and files differently.
- `git revert` creates a new commit that undoes an earlier one. Safer on shared branches.

### 4.2 checkout vs restore vs switch
- `git switch` changes branches.
- `git restore` discards or unstages file changes.
- `git checkout` is the older combined command.

### 4.3 What is git stash?
- Temporarily shelves uncommitted work so you can switch context.
- `git stash pop` restores and drops the stash. `git stash apply` restores and keeps it.

### 4.4 What is reflog?
- A local log of where `HEAD` has pointed.
- Recovers commits after a bad reset, rebase, or deleted branch.

[Back to Top](#table-of-contents)

---

## 5. Internals & Advanced Use

### 5.1 What are Git objects?
- **Blob**: file content.
- **Tree**: directory listing.
- **Commit**: snapshot plus metadata.
- **Tag**: named pointer, often annotated.
- Objects are content-addressed by hash.

### 5.2 What is HEAD?
- A pointer to the current commit, usually via the current branch.
- Detached HEAD means you checked out a commit directly.

### 5.3 Interactive rebase uses
- Squash fixup commits, reword messages, drop commits, and reorder history.
- Use on a feature branch before review when the team wants a clean history.

### 5.4 How do you handle large repositories?
- Shallow clone, sparse checkout, Git LFS for binaries, and regular history hygiene.
- Avoid committing build artifacts and secrets.

[Back to Top](#table-of-contents)

---

## 6. Study Tracks in This Repo

### 6.1 Topic index
- [01 Git Basics](./01_Git_Basics/Git_Basics.md)
- [02 Branching and Merging](./02_Branching_and_Merging/Branching_and_Merging.md)
- [03 Remote Repositories](./03_Remote_Repositories/Remote_Repositories.md)
- [04 GitHub Concepts](./04_GitHub_Concepts/GitHub_Concepts.md)
- [05 Undoing Changes](./05_Undoing_Changes/Undoing_Changes.md)
- [06 Staging and History](./06_Git_Staging_and_History/Staging_and_History.md)
- [07 Advanced Git Commands](./07_Advanced_Git_Commands/Advanced_Git_Commands.md)
- [08 Rebasing Concepts](./08_Rebasing_Concepts/Rebasing_Concepts.md)
- [09 Collaboration Workflow](./09_Collaboration_Workflow/Collaboration_Workflow.md)
- [10 Git Internals](./10_Git_Internals/Git_Internals.md)
- [11 Performance and Large Projects](./11_Performance_and_Large_Projects/Performance_and_Large_Projects.md)
- [12 Security](./12_Security/Security.md)
- [13 Real World Scenarios](./13_Real_World_Scenarios/Real_World_Scenarios.md)
- [14 Advanced GitHub Questions](./14_Advanced_GitHub_Questions/Advanced_GitHub_Questions.md)
- [15 Architecture Level Questions](./15_Architecture_Level_Questions/Architecture_Level.md)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
