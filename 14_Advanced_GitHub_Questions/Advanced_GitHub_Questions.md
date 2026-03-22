# Advanced GitHub Questions: Interview Questions and Answers

## 1. What are GitHub Actions runners?
A runner is the application that executes a job from a GitHub Actions workflow.
- **GitHub-hosted runners**: Managed by GitHub (Ubuntu, Windows, macOS).
- **Self-hosted runners**: Managed by you on your own servers or cloud.

## 2. What is a CI/CD pipeline in GitHub?
It's a workflow (YAML file) that automatically runs every time you push code. It might build your `.NET` app, run unit tests, and then deploy it to Azure or AWS.

## 3. What is GitHub Packages?
A software package hosting service that allows you to host your software packages (Docker images, NuGet, NPM, Maven) privately or publicly alongside your source code.

## 4. What are GitHub Codespaces?
A cloud-hosted, containerized VS Code environment. It allows you to start developing on a repository in seconds without any local setup.

## 5. What is Dependabot?
An automated tool that scans your dependencies (like NuGet packages) for vulnerabilities and automatically opens Pull Requests to update them to the latest secure version.

## 6. What is a Branch Protection Rule?
A security setting that prevents certain actions on important branches. You can:
- Require PRs before merging.
- Require status checks (passing tests) to pass.
- Restrict who can push to the branch.

## 7. What is a CODEOWNERS file?
A file in your repository that specifies which individuals or teams own specific files or directories. PRs modifying those files will automatically require their review.

## 8. What are GitHub Webhooks?
Webhooks allow you to build or set up integrations which subscribe to certain events on GitHub. When an event (like a push or a PR opening) occurs, GitHub sends an HTTP POST payload to the webhook's configured URL.

## 9. GitHub Apps vs. OAuth Apps
- **OAuth Apps**: Act on behalf of a **user**. They have the same permissions as the user who authorized them.
- **GitHub Apps**: Act on behalf of the **repository**. They have fine-grained permissions and are the recommended way to build integrations.

## 10. What is the GitHub API?
GitHub provides a REST and a GraphQL API, allowing developers to programmatically interact with repositories, issues, users, and more.

***

## 💡 Pro Tip: GitHub Environments
Environments allow you to describe where your code is deployed (e.g., `production`, `staging`). You can set "protection rules" for environments, such as requiring a manual approval from a manager before a deployment job can run.
