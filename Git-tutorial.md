# Quick Git Guide

Git is a version control system that is primarily run from the terminal (or command line). This means you’ll enter commands directly into the terminal to perform actions like cloning repositories, committing changes, pushing code, and more. By using Git in the terminal, you have full control over your code versioning and can interact directly with GitHub or other remote repositories efficiently.
You can use a variety of terminals like `Command Prompt`, `PowerShell`, `Git Bash`, or terminal in VS code

Hey team! Here's a simple guide to get started with Git.

## 1. Install Git
Download Git for your OS: [Git Download](https://git-scm.com/downloads)
On the terminal window check the installation by running command:
```bash
git --version
```

## 2. Set Up Git
Add your name and email to global settings:
```bash
git config --global user.name "Your Name"
git config --global user.email you@example.com
```

## 3. Create a [Personal Access Token (PAT)](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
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

## 6. Ignoring Files You Don't Want to Push
There are files you don't want to push to GitHub, like the `node_modules` folder or certain `.json` files. To avoid tracking them, use a `.gitignore` file. This file lists everything Git should ignore.
You can easily find templates for `.gitignore` online. For example, search for a `.gitignore` template for Node.js and VS Code.

## 7. Working with a Remote Repository
now you can create a new repository on GitHub or clone an existing one.
1. Open your terminal
2. Use `cd` directories to the desired location. For example:
```bash
cd path/to/your/directory
```
3. Once you’re in the correct folder, run the following command to clone the repository:
```bash
git clone https://github.com/username/repository-name.git
```
Replace `username` with the GitHub username and `repository-name` with the name of the repository you want to clone. (or copy the link to the repository from github.com)

This will copy the repository into your current directory.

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
