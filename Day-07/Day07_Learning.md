# Day 7 — Learnings

## What I Learned Today

Today, I learned how Git combines changes from different branches using **merging**. I explored different types of merges, understood what merge conflicts are, and learned that conflicts are a normal part of collaboration rather than errors.

---

## Key Learnings

- A **merge** combines changes from one branch into another.
- The `git merge` command is used to integrate the work of one branch into another, usually into the `main` branch.
- Before merging, you should switch to the branch that will receive the changes.
- A **Fast-Forward Merge** occurs when the target branch has no new commits, allowing Git to simply move the branch pointer forward.
- A **Three-Way Merge** occurs when both branches have new commits, requiring Git to combine their histories.
- A **Merge Commit** is a special commit created during a Three-Way Merge that records the integration of two branches.
- A **Merge Conflict** occurs when Git cannot automatically determine how to combine changes made to the same part of a file.
- Git marks conflicting sections and asks the developer to manually decide which changes should be kept.
- After resolving a conflict, the file must be staged using `git add` and the merge completed with `git commit`.
- Keeping branches small, merging frequently, writing clear commit messages, and communicating with teammates helps reduce merge conflicts.

---

## Commands Learned

```bash
git merge <branch-name>
git add <file-name>
git commit
```

---

## Biggest Takeaway

> **Merge conflicts aren't mistakes—they're Git asking for your decision.**

Merging allows developers to combine work from different branches while preserving project history. When conflicts occur, Git doesn't guess which change is correct—it lets the developer make the final decision, ensuring the project's integrity.