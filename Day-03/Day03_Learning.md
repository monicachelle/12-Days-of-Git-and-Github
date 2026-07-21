# Day 3 — Learnings

## What I Learned Today

Today, I learned where Git actually begins tracking a project. Before using Git commands like `git add` or `git commit`, a project must first become a **Git repository**. I also understood how Git tracks files through different states and always knows the current status of a project.

---

## Key Learnings

- A **repository (repo)** is a project folder that Git uses to track files and maintain their complete history.
- Git works with two types of repositories:
  - **Local Repository** – Stored on your computer for development.
  - **Remote Repository** – Hosted online (e.g., GitHub) for collaboration and backup.
- A project becomes a Git repository by running the `git init` command.
- The `git init` command creates a hidden **`.git`** folder inside the project.
- The **`.git`** folder stores:
  - Commit history
  - Branches
  - Repository configuration
  - References
  - Metadata required by Git
- The `.git` folder is the heart of every Git repository and should never be modified manually.
- The `git status` command shows the current state of the repository and helps you understand what is happening in your project.
- Every file in Git moves through a lifecycle before becoming part of the project's history:
  1. Untracked
  2. Tracked
  3. Modified
  4. Staged
  5. Committed
- The **Staging Area** acts as a checkpoint where you choose which changes should be included in the next commit.
- A **commit** is a snapshot of your project at a specific point in time.

---

## Commands Learned

```bash
git init
git status
```

---

## Biggest Takeaway

> **Git always knows the current state of your project.**

Once a folder is initialized as a Git repository, Git continuously tracks the state of your files and records changes as they move from **Untracked → Tracked → Modified → Staged → Committed**.

Understanding this workflow made it clear that Git isn't just storing files—it's managing the complete history of a project in an organized and reliable way.