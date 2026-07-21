# Day 12 — Learnings

## What I Learned Today

Today, I learned how professional developers use Git beyond the basic commands. I explored advanced concepts like **Stash**, **Rebase**, and **Cherry-pick**, and understood how they fit into real-world development workflows. More importantly, I realized that Git is not just a tool for version control—it's a way of thinking about managing changes, collaborating with others, and building software in an organized and reliable manner.

---

## Key Learnings

- Professional developers use Git as part of a structured workflow rather than as a collection of individual commands.
- The `git stash` command temporarily saves uncommitted changes, allowing developers to switch branches or work on urgent tasks without creating incomplete commits.
- Stashed changes can later be restored using `git stash pop`.
- **Git Rebase** is used to move or replay commits onto another branch, creating a cleaner and more linear project history.
- Unlike merging, **Rebase** rewrites commit history and should be used carefully, especially on shared branches.
- The `git cherry-pick` command copies a specific commit from one branch and applies it to another branch without merging the entire branch.
- Cherry-pick is useful when only a particular change or bug fix needs to be transferred to another branch.
- A typical Git workflow involves creating a repository, creating feature branches, making meaningful commits, pushing changes to GitHub, opening Pull Requests, reviewing code, merging approved changes, and creating releases.
- **Git Flow** is a branching strategy that organizes development using branches such as `main`, `develop`, `feature`, `release`, and `hotfix`.
- Following a consistent workflow improves collaboration, reduces conflicts, and keeps project history organized.
- Throughout this journey, I learned how Git and GitHub work together to support version control, collaboration, documentation, and project management.

---

## Commands Learned

```bash
git stash

git stash pop

git rebase <branch-name>

git cherry-pick <commit-hash>
```

---

## Biggest Takeaway

> **Git isn't a list of commands. It's a mindset for managing change and collaborating on software.**

Over these twelve days, I learned that Git is much more than a version control system. It helps developers experiment safely, maintain a clear history of their work, collaborate efficiently with teams, and continuously improve software. Understanding the workflow and the reasoning behind each command is far more valuable than simply memorizing commands, and this journey has given me a strong foundation to continue exploring real-world software development.