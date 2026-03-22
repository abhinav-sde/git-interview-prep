# Remote Repositories: Interview Questions and Answers

## 1. What is a Remote Repository?
A remote repository is a version of your project that is hosted on the internet or a network somewhere. It allows collaboration among team members. Common hosts include GitHub, GitLab, and Bitbucket.

## 2. What does `git remote` do?
`git remote` allows you to manage the set of tracked repositories ("remotes").
- `git remote -v`: List all currently configured remote connections.
- `git remote add <name> <url>`: Add a new remote.

## 3. Difference between `origin` and `upstream`
- **`origin`**: The default name Git gives to the server you cloned from. It points to *your* fork/repository.
- **`upstream`**: Generally used to refer to the original repository from which you forked. It helps keep your fork in sync with the central project.

## 4. What does `git push` do?
It uploads your local repository commits to a remote repository. It updates the remote-tracking branches in the process.

## 5. What does `git pull` do internally?
`git pull` is a combination of two commands:
1. `git fetch`: Gathers the latest changes from the remote server.
2. `git merge`: Integrates those changes into your current local branch.

## 6. How do you push a new branch to remote?
Use the `-u` (or `--set-upstream`) flag to link your local branch to a remote one:
`git push -u origin <branch-name>`

## 7. How do you track a remote branch?
Tracking a remote branch means your local branch is linked to a remote one.
- When you clone, the `main` branch is automatically tracked.
- For other branches: `git checkout --track origin/<branch-name>`

## 8. How do you remove a remote repository?
`git remote remove <name>`

## 9. What is `git fetch --all`?
It fetches all updates for all configured remotes and all their branches, but it does not merge any changes into your working directory.

## 10. Difference between `git pull` and `git fetch + merge`
They are functionally identical, but `fetch + merge` is considered safer because it allows you to inspect changes (`git log origin/main`) before integrating them into your local work.

***

## 💡 Advanced Tip: Bare Repositories
A **Bare Repository** (created with `git init --bare`) is a repository that doesn't have a working directory. You can't edit files or commit inside it. It is strictly used as a central "truth" server for developers to push and pull from.
