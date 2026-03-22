# Git Basics: Interview Questions and Answers

## 1. What is Git?
Git is a **Distributed Version Control System (DVCS)** used to track changes in source code during software development. It allows multiple developers to work on the same project simultaneously without overwriting each other's changes.

## 2. What is Version Control?
Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later. It allows you to:
- Revert files back to a previous state.
- Revert the entire project back to a previous state.
- Compare changes over time.
- See who last modified something that might be causing a problem.

## 3. Difference between Git and Centralized Version Control Systems (CVCS)
| Feature | Git (Distributed) | Centralized (e.g., SVN, Perforce) |
| :--- | :--- | :--- |
| **Storage** | Every user has a full copy of the repository history. | Only the central server has the history. |
| **Offline Work** | You can commit, branch, and view history offline. | Requires a connection to the server for most operations. |
| **Speed** | Very fast (most operations are local). | Slower (dependent on network latency). |
| **Risk** | No single point of failure. | If the server goes down, no one can collaborate or view history. |

## 4. What is a Repository?
A repository (or "repo") is a directory or storage space where your project's files and the entire history of their changes are kept. It contains a `.git` folder that tracks all the metadata and version history.

## 5. What is the difference between Git and GitHub?
- **Git**: A command-line tool (software) that manages version control locally on your machine.
- **GitHub**: A cloud-based hosting service that lets you manage Git repositories online. It adds social features, task management, and CI/CD tools.

## 6. What is the Working Directory in Git?
The working directory consists of the files you are currently working on. These files are pulled out of the compressed database in the Git directory and placed on your disk for you to modify.

## 7. What is the Staging Area (Index)?
The staging area is a file (usually kept in your Git directory) that stores information about what will go into your next commit. You can think of it as a "pre-commit" area where you prepare your snapshot.

## 8. What is a Commit?
A commit is a **snapshot** of your changes at a specific point in time. Each commit has a unique SHA-1 hash, an author, a timestamp, and a commit message.

## 9. What is a Branch?
A branch is essentially a pointer to a specific commit. It allows you to diverge from the main line of development and continue to work without affecting that main line (e.g., for feature development).

## 10. What is HEAD in Git?
`HEAD` is a symbolic reference to the branch you are currently working on. It effectively points to the latest commit in your current branch.

## 11. What does `git init` do?
It initializes a brand new Git repository in your current directory. It creates a `.git` sub-folder that contains all the necessary repository files.

## 12. What does `git clone` do?
It creates a local copy of a remote repository. It not only downloads the files but also sets up the remote tracking branches and the full history.

## 13. Difference between `git pull` and `git fetch`
- **`git fetch`**: Downloads the latest changes from the remote server but **does not merge** them into your local work. It just updates your remote-tracking branches (e.g., `origin/main`).
- **`git pull`**: Performs a `git fetch` followed immediately by a `git merge`. It brings the changes down and integrates them into your current branch.

## 14. What does `git status` show?
It shows the state of the working directory and the staging area. It lets you see which changes have been staged, which haven't, and which files aren't being tracked by Git.

## 15. What does `git add` do?
It adds changes in the working directory to the staging area. It tells Git that you want to include these specific changes in the next commit.
- `git add <file>`: Adds a specific file.
- `git add .`: Adds all modified and new files.

## 16. What does `git commit` do?
It takes the contents of the staging area and stores them as a new snapshot (commit) in the local repository.
- `git commit -m "Message"`: Commits with a message.

## 17. What does `git log` show?
It displays the history of commits in the current branch, showing the commit hash, author, date, and commit message.

## 18. How do you check changes before committing?
- `git status`: To see which files are modified.
- `git diff`: To see the actual line-by-line changes in the working directory that are NOT yet staged.
- `git diff --staged`: To see changes that ARE staged and ready to be committed.

## 19. How do you undo changes in Git?
- **Unstaging a file**: `git reset HEAD <file>`
- **Discarding local changes (uncommitted)**: `git checkout -- <file>` or `git restore <file>`
- **Changing last commit**: `git commit --amend`

## 20. What is `.gitignore`?
It is a text file that tells Git which files or directories to ignore in a project (e.g., `node_modules`, `.env`, build artifacts like `/bin` or `/obj`).

***

## 💡 Pro Tip: The Three States of Git
Always remember the "Git Workflow":
1. **Modified**: You have changed the file but have not committed it to your database yet.
2. **Staged**: You have marked a modified file in its current version to go into your next commit snapshot.
3. **Committed**: The data is safely stored in your local database.
