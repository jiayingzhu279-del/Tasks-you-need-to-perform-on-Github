# Essential GitHub Tasks for Beginners
A Logical, Step-by-Step Workflow

## 1. Create a GitHub Account
Before you can use GitHub features, you need an account.

### What you need to know
- Your account includes a username, which becomes part of your repository URLs.
- You can set up SSH keys or use HTTPS to authenticate when pushing from your computer.

## 2. Install Git
GitHub relies on Git, so installing it locally is essential.

### What you need to know
- Git is a distributed version control system.
- Your machine holds the full history of your project.

### Example (macOS)
```bash
brew install git
```

## 3. Configure Git (Local Setup)
Set your identity so Git can label your commits properly.

### Commands
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 4. Create or Choose a Project
Your project will become a repository.

### Start a project
```bash
mkdir my-project
cd my-project
```

## 5. Initialize a Git Repository
```bash
git init
```

## 6. Create Files and Make Changes
View changes:
```bash
git status
```

## 7. Stage Changes
```bash
git add <filename>
```

## 8. Commit Changes
```bash
git commit -m "Add initial project files"
```

## 9. Create a Repository on GitHub

## 10. Connect Local Repository to GitHub
```bash
git remote add origin https://github.com/<username>/<repo-name>.git
```

## 11. Push Local Commits to GitHub
```bash
git branch -M main
git push -u origin main
```

## 12. Create and Use Branches
```bash
git checkout -b feature-update
```

## 13. Push Branches and Open Pull Requests

## 14. Review, Merge, or Close Pull Requests

## 15. Manage Issues

## 16. Clone and Fork Repositories
```bash
git clone https://github.com/user/repo.git
```

## 17. Pull Updates from GitHub
```bash
git pull
```