# Version Control with Git and GitHub

## 1. Introduction

Git is a distributed version control system used to track changes in source code. GitHub is an online platform that hosts Git repositories and supports collaboration.

## 2. Basic Git Commands

| Command | Purpose |
|---|---|
| `git init` | Initialize a repository |
| `git add .` | Stage changes |
| `git commit -m "message"` | Save changes |
| `git status` | Check repository status |
| `git log --oneline` | View commit history |
| `git push` | Upload changes to GitHub |
| `git pull` | Download remote changes |

## 3. Branching

Branches allow developers to work on features independently without changing the main branch.

Example:

`git branch feature-name`

`git switch feature-name`

## 4. Collaboration Using Pull Requests

1. Create a feature branch.
2. Make changes.
3. Commit the changes.
4. Push the branch to GitHub.
5. Open a Pull Request.
6. Review and merge the Pull Request.

## 5. Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes. Developers resolve conflicts by editing the affected files, staging the resolution, and committing the result.

## 6. Benefits of Version Control

- Tracks project changes.
- Supports teamwork.
- Allows developers to work on separate branches.
- Helps recover previous versions.
- Makes code review easier.