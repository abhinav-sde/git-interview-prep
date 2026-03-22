# Performance & Large Projects: Interview Questions and Answers

## 1. What is Shallow Clone?
A shallow clone (`git clone --depth 1`) downloads only the most recent commit of a repository, rather than the entire history. This is much faster and saves bandwidth for large projects where you only need the latest code (e.g., in CI pipelines).

## 2. What is `git sparse-checkout`?
It allows you to only check out a few specific directories or files from a repository, while ignoring the rest. This is essential for working in massive monorepos where you might only need 1% of the code on your disk.

## 3. What is Git LFS (Large File Storage)?
Git is not great at handling large binary files (images, videos, datasets) because it stores a full copy of every version. **Git LFS** replaces these files with tiny text pointers inside Git, and stores the actual large files on a separate server.

## 4. How do you handle large repositories?
- Use **Git LFS** for binaries.
- Use **Shallow Clones** in CI.
- Use **Sparse Checkout** to limit local files.
- Run `git gc` (Garbage Collection) to optimize the object database.
- Use **Scalar** (by Microsoft) to manage extremely large repos (like Windows or Office).

## 5. Monorepo vs. Multirepo
- **Monorepo**: All projects/services live in one single Git repository.
    - *Pros*: Easier code sharing, atomic changes across services.
    - *Cons*: Tooling performance issues, complex CI/CD.
- **Multirepo**: Each project/service has its own repository.
    - *Pros*: Better isolation, faster tooling, independent scaling.
    - *Cons*: Harder to manage cross-project dependencies and global changes.

***

## 💡 Pro Tip: Git Commit Graph
In very large repositories, calculating commit history and branch merges can become slow. Git uses a file called `commit-graph` to store a structured summary of the history DAG, which drastically speeds up commands like `git log --graph`.
