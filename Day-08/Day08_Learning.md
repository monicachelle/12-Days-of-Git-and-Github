# Day 8 — Learnings

## What I Learned Today

Today, I learned that making mistakes in Git doesn't have to be stressful. Git provides several commands to undo changes, recover previous versions, and even fix commits that have already been created. Understanding when to use commands like **restore**, **reset**, **revert**, and **amend** gave me more confidence to experiment without worrying about losing my work.

---

## Key Learnings

- The `git restore` command is used to discard **uncommitted changes** and restore a file to its last committed state.
- `git restore` only affects the **Working Directory** and does not change commit history.
- The `git reset` command moves the current branch back to a previous commit.
- Git provides three reset modes:
  - **Soft Reset** – Removes commits but keeps all changes staged.
  - **Mixed Reset** – Removes commits and unstages changes while keeping them in the working directory.
  - **Hard Reset** – Removes commits and permanently discards staged and working directory changes.
- A **Soft Reset** is useful when you want to recommit your changes.
- A **Mixed Reset** is useful when you want to reorganize or review your changes before staging them again.
- A **Hard Reset** should be used carefully because it permanently deletes uncommitted changes.
- The `git revert` command safely undoes a commit by creating a **new commit** that reverses the changes.
- `git revert` is preferred over `git reset` for commits that have already been shared with others because it preserves project history.
- The `git commit --amend` command allows you to modify the most recent commit by updating its message or adding forgotten changes.
- Git makes it possible to recover many committed changes, making accidental mistakes much less risky.
- A **Detached HEAD** state occurs when you check out a specific commit instead of a branch.
- In a Detached HEAD state, you can inspect older versions of a project, but new commits won't belong to any branch unless you create one.

---

## Commands Learned

```bash
git restore <file-name>

git reset --soft <commit-hash>

git reset --mixed <commit-hash>

git reset --hard <commit-hash>

git revert <commit-hash>

git commit --amend
```

---

## Biggest Takeaway

> **Git gives confidence because mistakes are recoverable.**

Whether it's undoing uncommitted changes, fixing an incorrect commit, or safely reversing changes that have already been shared, Git provides the right tools for different situations. Learning these commands made me realize that version control isn't just about tracking progress—it's also about giving developers the confidence to experiment and recover when things don't go as planned.