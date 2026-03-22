# GitHub Concepts: Interview Questions and Answers

## 1. What is GitHub?
GitHub is a web-based platform used for version control and collaboration. It uses Git for its core versioning functionality but adds a UI, issue tracking, project management, and automation tools (Actions).

## 2. What is a Pull Request (PR)?
A Pull Request is a way to notify team members that you have completed a feature or fix and want to merge it into another branch (usually `main`). It allows for discussion, code review, and automated testing before the code is integrated.

## 3. Difference between Pull Request and Merge
- **Merge**: A Git command that combines two branches.
- **Pull Request**: A GitHub-specific feature that facilitates the *process* of merging. It wraps the merge in a social and administrative workflow (review, approval, CI checks).

## 4. What is a Fork?
A fork is a personal copy of someone else's repository. Forking allows you to freely make changes without affecting the original project.

## 5. Difference between Fork and Clone
- **Fork**: Creates a copy on the **server** (GitHub). You get a new server-side URL.
- **Clone**: Creates a copy on your **local machine**.

## 6. What are GitHub Issues?
A built-in tracking system for bugs, enhancements, and tasks. Issues allow you to label, assign, and discuss work within the context of a repository.

## 7. What are GitHub Actions?
GitHub Actions is a CI/CD (Continuous Integration / Continuous Deployment) platform that allows you to automate your build, test, and deployment pipeline.

## 8. What are GitHub Workflows?
A workflow is a configurable automated process (written in YAML) that will run one or more jobs. Workflows are defined in the `.github/workflows` directory.

## 9. What is Code Review in GitHub?
It's the process where developers examine each other's code in a PR. Reviewers can leave comments, request changes, or approve the code.

## 10. What is a Protected Branch?
A protected branch (usually `main`) has rules that prevent direct pushes, require PRs for changes, and require status checks (like tests passing) or reviews to be completed before merging.

## 11. What is GitHub Project Board?
It's a project management tool (like Trello or Jira) built into GitHub that uses cards and columns to help organize and prioritize work.

***

## 💡 Pro Tip: GitHub Releases
GitHub Releases allow you to package software, release notes, and binary files for users to download. They usually correspond to a Git Tag.
