# Day 2 — Learnings

## What I Learned Today

Day 2 focused on understanding Git itself—what it is, how it works, and why it has become the most widely used Version Control System.

### Key Learnings

- Git is a **Distributed Version Control System (DVCS)** used to track and manage changes in projects.
- Git is a software application, not a programming language.
- Git and GitHub are different:
  - Git manages project history.
  - GitHub hosts Git repositories online and enables collaboration.
- The term **Distributed Version Control System** can be understood by breaking it into four parts:
  - **Version** – A saved state of a project.
  - **Control** – Managing and tracking project changes.
  - **Distributed** – Every developer has a complete copy of the repository.
  - **System** – Components working together to manage project history.
- Git's distributed architecture allows developers to:
  - Work offline.
  - Perform most operations locally.
  - Collaborate efficiently.
  - Maintain a complete project history.
- Git follows a four-step workflow:
  1. Working Directory
  2. Staging Area
  3. Local Repository
  4. Remote Repository
- The Staging Area allows developers to choose which changes should be included in the next commit.
- The Local Repository stores the complete history of the project.
- The Remote Repository (such as GitHub) is used to share and collaborate on projects.
- Git must be installed and configured before use by setting a username and email address.

## Commands Learned

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --list
git config user.name
git config user.email
```

## Biggest Takeaway

> **Git is the engine that manages your project's history. GitHub is the platform that helps you share and collaborate on that history.**

Once I understood this distinction, Git became much easier to understand.