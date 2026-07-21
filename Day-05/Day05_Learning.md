# Day 5 — Learnings

## What I Learned Today

Today, I learned how Git remembers every change made to a project. I explored how Git stores commit history and discovered commands that help view, inspect, compare, and understand the evolution of a project over time.

---

## Key Learnings

- Git maintains a complete **commit history** of every change made in a repository.
- Every commit has a unique identifier called a **Commit Hash**.
- A Commit Hash allows Git to uniquely identify and reference a specific commit.
- The `git log` command displays the complete commit history of a repository.
- The `git log --oneline` command provides a compact view of the commit history.
- The `git show` command displays detailed information about a specific commit, including the changes it introduced.
- The `git diff` command compares changes between different versions of files or commits.
- The `git blame` command shows who last modified each line of a file and when it was changed.
- Reading commit history helps developers understand how a project has evolved over time.
- A well-maintained commit history makes debugging, collaboration, and tracking progress much easier.

---

## Commands Learned

```bash
git log
git log --oneline
git show
git diff
git blame
```

---

## Biggest Takeaway

> **Every commit tells a story.**

Git doesn't just store the latest version of a project—it preserves its entire journey. By exploring commit history, developers can understand past changes, trace bugs, and confidently navigate a project's evolution.