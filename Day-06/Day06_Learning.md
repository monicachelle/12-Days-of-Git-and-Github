# Day 6 — Learnings

## What I Learned Today

Today, I learned how Git allows developers to work on new features and fix bugs without affecting the main project. I understood why branches exist, how to create and switch between them, and how they enable multiple developers to work on the same project simultaneously.

---

## Key Learnings

- A **branch** is an independent line of development within a Git repository.
- Branches allow developers to work on new features or bug fixes without affecting the stable version of the project.
- The **main** branch contains the primary and stable version of the project.
- Developers usually avoid making experimental changes directly on the **main** branch.
- A **feature branch** is created to develop a specific feature or fix a particular issue.
- The `git branch` command is used to create and view branches.
- Creating a branch does **not** automatically switch to it.
- The `git switch` command is used to move from one branch to another.
- The `git switch -c` command creates a new branch and switches to it in a single step.
- Older versions of Git use `git checkout` and `git checkout -b` for switching and creating branches.
- Each branch has its own commits and development history.
- Branches make **parallel development** possible, allowing multiple developers to work on different features at the same time.
- Once a feature is complete and tested, it can later be merged back into the **main** branch.

---

## Commands Learned

```bash
git branch
git switch <branch-name>
git switch -c <branch-name>
git checkout <branch-name>
git checkout -b <branch-name>
```

---

## Biggest Takeaway

> **Branches allow safe experimentation.**

Branches let developers build features, fix bugs, and test ideas without risking the stability of the main project. They are one of Git's most powerful features, making collaboration, organization, and parallel development much easier.