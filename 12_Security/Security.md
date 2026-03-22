# Security in Git: Interview Questions and Answers

## 1. What is Commit Signing?
Wait, wait. Commit signing is the process of using a cryptographic key to verify that a commit actually came from the person who claims to have sent it. It prevents "spoofing".

## 2. What is GPG Signing?
GPG (GNU Privacy Guard) is the tool usually used for commit signing. You generate a GPG key pair, add your public key to GitHub, and then configure Git to sign your commits:
`git config --global user.signingkey <key-id>`
`git config --global commit.gpgsign true`

## 3. How do you prevent secrets in Git?
- **`.gitignore`**: Never track files like `.env`, `config.json`, or service account keys.
- **Pre-commit Hooks**: Use tools like `git-secrets` or `trufflehog` that scan your staged changes for patterns resembling API keys before allowing a commit.
- **Environment Variables**: Store secrets in the environment, not the code.

## 4. What is GitHub Secret Scanning?
A security feature where GitHub automatically scans repositories for known types of secrets (API keys, tokens). If a secret is found in a public repository, GitHub notifies the service provider so they can revoke the secret. For private repos, it alerts the owners.

## 5. What are Deploy Keys?
A deploy key is an SSH key that is stored on your server and grants access to a single GitHub repository. This allows your server to pull (or push) code without needing a personal user account.

***

## 💡 Advanced Tip: Signed-Off-By
The `--signoff` or `-s` flag adds a `Signed-off-by: Name <email>` line to the end of the commit message. This is different from GPG signing; it's a legal statement (usually for open source) that you have the right to submit the code under the project's license.
