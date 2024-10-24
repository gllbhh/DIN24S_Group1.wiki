# Quick Git Guide

Hey team! Here's a simple guide to get started with Git.

## 1. Install Git
Download Git for your OS: [Git Download](https://git-scm.com/downloads)

## 2. Set Up Git
Add your name and email to global settings:
```bash
git config --global user.name "Your Name"
git config --global user.email you@example.com
```

## 3. Create a Personal Access Token (PAT)
- Generate a PAT from your GitHub account.
- Save the token securely (you’ll only see it once).
- When Git prompts for a password, **use the token**.

## 4. Store Credentials
To avoid entering the token each time:
```bash
git config --global credential.helper store
```

## 5. Optional - Set VS Code as Default Editor
```bash
git config --global core.editor "code --wait"
```

## 6. Working with a Remote Repository
- Create a new repository on GitHub or clone an existing one.

## 7. Ignoring Files You Don't Want to Push
There are files you don't want to push to GitHub, like the `node_modules` folder or certain `.json` files. To avoid tracking them, use a `.gitignore` file. This file lists everything Git should ignore.

You can easily find templates for `.gitignore` online. For example, search for a `.gitignore` template for Node.js and VS Code.

## 8. Typical Git Workflow
Use these steps when working on code:
```bash
git pull                # Sync with remote
git status              # Check changes
git add -A              # Stage all changes
git commit -m "Message" # Commit with a message
git push                # Push changes
```

## 9. Additional Resource
For a deeper dive, check out this video: [Git Tutorial Video](https://www.youtube.com/watch?v=8JJ101D3knE)
