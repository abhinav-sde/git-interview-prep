# Collaboration Workflow: Interview Questions and Answers

## 1. What is Git Flow?
Git Flow is a legacy but popular branching model that uses:
- `master/main` for production code.
- `develop` for pre-production code.
- `feature/` branches for new additions.
- `release/` branches for preparing a new production release.
- `hotfix/` branches to fix bugs in production quickly.

## 2. What is GitHub Flow?
A much simpler workflow than Git Flow. It consists of:
- Anything in the `main` branch is deployable.
- To work on something new, create a branch from `main` with a descriptive name.
- Commit to that branch locally and regularly push to the server.
- Open a Pull Request for feedback and merge into `main` after approval.
- Deploy immediately after merging.

## 3. What is Trunk-Based Development?
A workflow where developers merge small, frequent updates to a single branch (the "trunk", usually `main`). It avoids long-lived feature branches and reduces merge hell. It often relies on **Feature Flags** to hide unfinished features.

## 4. Difference between Feature Branch and Release Branch
- **Feature Branch**: Used to develop a single feature or fix. It's usually short-lived and deleted after merging.
- **Release Branch**: Used to support a specific release cycle. No new features are added here; only bug fixes and documentation related to the release.

## 5. What is a Hotfix Branch?
A branch created from the production branch (`main`) to quickly address a critical bug in the live environment. Once fixed, it's merged into both `main` and the current development branch.

## 6. What is a Release Branch?
(See #4). It's a "hardening" branch where you prepare the code for a production release, doing final testing and small polish fixes.

## 7. How does CI/CD integrate with GitHub?
GitHub uses **Webhooks** or **GitHub Actions** to trigger automated processes. When you push code or open a PR:
1. **CI (Continuous Integration)**: Automatically builds and runs tests on your code.
2. **CD (Continuous Deployment)**: Automatically deploys the code to staging or production environments if CI passes.

## 8. What happens when multiple developers push code simultaneously?
The first person to push succeeds. The second person will have their push rejected with a "rejected - non-fast-forward" error. They must:
1. `pull` the latest changes.
2. Resolve any conflicts locally.
3. Commit the resolution.
4. `push` again.

***

## 💡 Advanced Tip: Code Owners
In GitHub, you can use a `CODEOWNERS` file. It automatically defines which individuals or teams are responsible for code in a repository. When someone opens a PR that modifies files they "own", they are automatically requested for review.
