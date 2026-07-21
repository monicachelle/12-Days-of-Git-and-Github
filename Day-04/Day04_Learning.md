# Day 4 — Learnings

## What I Learned Today

Today, I learned how Git saves changes in a controlled way instead of automatically recording every edit. I understood the purpose of the **Working Directory**, **Staging Area**, and **Local Repository**, and how commits become meaningful checkpoints in a project's history.

---

## Key Learnings

- Every change starts in the **Working Directory**, where files are created, edited, or deleted.
- The **Staging Area** acts as a checkpoint where you choose which changes should be included in the next commit.
- The **Local Repository** stores all commits on your computer and maintains the project's history.
- The `git add` command moves selected changes from the Working Directory to the Staging Area.
- The `git commit` command saves staged changes as a permanent snapshot of the project.
- A **commit** is not just a save—it is a meaningful checkpoint in the project's history.
- Every commit should have a clear and descriptive **commit message** so the purpose of the change is easy to understand later.
- Good commit messages make it easier to review project history and collaborate with others.
- **HEAD** points to the latest commit in the current branch and represents your current position in the project's history.
- Git stores projects as **snapshots**, meaning each commit captures the complete state of the project at a specific point in time.

---

## Commands Learned

```bash
git add
git commit -m "message"
```

---

## Biggest Takeaway

> **Commits are meaningful checkpoints, not simple saves.**

Git gives developers complete control over what gets recorded in a project's history. By staging changes before committing them, Git helps create a clean, organized, and meaningful timeline of a project's development.