# Day 12 — Thinking Like a Developer

> **Core Question:**  
> **How do professionals use Git every day?**

---

# Introduction

Over the past eleven days, you've learned the fundamentals of Git and GitHub—from creating repositories and making commits to branching, merging, collaborating, and maintaining professional repositories.

Throughout this journey, you've seen that Git is much more than a collection of commands. Every command serves a purpose in helping developers manage changes, collaborate effectively, and maintain a reliable history of their projects.

This final lesson brings everything together by introducing a few advanced Git concepts and showing how all the pieces fit into a real-world development workflow.

Rather than focusing on individual commands, today's goal is to understand **how professional developers think when using Git every day.**

---

# Learning Objectives

By the end of this chapter, you will understand:

- What Git Stash is
- The basic idea behind Git Rebase
- What Cherry-pick does
- How developers use Git in their daily workflow
- What Git Flow is
- The complete end-to-end Git workflow
- How all the Git and GitHub concepts you've learned work together

---

# Thinking Like a Developer

When beginners learn Git, they often focus on memorizing commands.

Professional developers think differently.

Instead of asking:

> "Which Git command should I use?"

They ask:

- What problem am I trying to solve?
- How can I keep the project history clean?
- Will my teammates understand these changes?
- Is there a safer workflow?

Git becomes a tool that supports good development practices rather than simply recording changes.

---

# Git Stash

Sometimes you're working on a feature when an urgent task appears.

For example:

- A production bug needs immediate attention.
- Your teammate asks you to fix something quickly.
- You need to switch branches before finishing your current work.

Instead of committing incomplete work, Git provides **Stash**.

The `git stash` command temporarily saves your uncommitted changes and restores your working directory to a clean state.

Syntax:

```bash
git stash
```

Later, when you're ready to continue your work, you can restore the saved changes.

```bash
git stash pop
```

---

# Why Use Git Stash?

Git Stash is useful when you want to:

- Pause your current work.
- Switch branches safely.
- Work on an urgent issue.
- Avoid creating unnecessary commits for incomplete work.

Think of Stash as placing your unfinished work on a temporary shelf until you're ready to continue.

---

# Rebase (Basic Understanding)

When multiple developers work on different branches, Git provides different ways to combine changes.

You've already learned about **Merge**.

Another approach is **Rebase**.

Rebase takes the commits from one branch and places them on top of another branch, creating a cleaner and more linear project history.

Before Rebase:

```text
main
A ── B ── C

feature
      \
       D ── E
```

After Rebase:

```text
main
A ── B ── C ── D ── E
```

Unlike Merge, Rebase rewrites commit history.

For this reason, Rebase should be used carefully, especially on branches that have already been shared with other developers.

---

# Merge vs Rebase

| Merge | Rebase |
|--------|--------|
| Preserves branch history | Creates a linear history |
| Creates a merge commit | Does not create a merge commit |
| Safe for shared branches | Best used on local branches |
| Easier to understand | Produces a cleaner commit history |

Both approaches are useful, and developers choose one based on the team's workflow and project requirements.

---

# Biggest Idea So Far

> **Professional developers don't memorize Git commands—they understand workflows and choose the right tool for each situation.**

# Cherry-pick

Sometimes you don't want to merge an entire branch—you only need one specific commit from it.

Git provides the **Cherry-pick** command for this purpose.

The `git cherry-pick` command copies a selected commit from one branch and applies it to another branch.

Syntax:

```bash
git cherry-pick <commit-hash>
```

Example:

Suppose your **feature** branch contains several commits, but only one of them fixes an important bug.

Instead of merging the whole branch, you can cherry-pick just that bug-fix commit into another branch.

Cherry-pick is useful when:

- Moving a bug fix to another branch.
- Reusing a specific feature.
- Applying one commit without merging everything.

---

# Git Workflow

Professional developers follow a structured workflow rather than randomly running Git commands.

A typical workflow looks like this:

1. Create or clone a repository.
2. Create a feature branch.
3. Write code.
4. Stage the changes.
5. Commit with a meaningful message.
6. Push the branch to GitHub.
7. Open a Pull Request.
8. Participate in a Code Review.
9. Merge the changes.
10. Continue with the next task.

Following a consistent workflow keeps projects organized and makes collaboration easier.

---

# Git Flow

**Git Flow** is a popular branching strategy used in many software projects.

Instead of working only on the `main` branch, developers use different branches for different purposes.

Common branches include:

- **main** – Stable production-ready code.
- **develop** – Ongoing development.
- **feature** – New features.
- **release** – Preparing a new release.
- **hotfix** – Urgent fixes for production.

Example:

```text
main
 │
 ├───────────────┐
 │               │
develop          │
 │               │
 ├── feature/login
 ├── feature/profile
 └── feature/dashboard

release

hotfix
```

This branching strategy helps teams work on multiple features simultaneously while keeping the production code stable.

---

# End-to-End Git Workflow

Everything you've learned over the past twelve days comes together in a complete software development workflow.

```text
Create Repository
        │
        ▼
Create Branch
        │
        ▼
Develop Feature
        │
        ▼
Stage Changes
        │
        ▼
Commit Changes
        │
        ▼
Push to GitHub
        │
        ▼
Open Pull Request
        │
        ▼
Code Review
        │
        ▼
Merge
        │
        ▼
Create Release
```

This workflow is followed by developers in professional software teams and open-source projects around the world.

---

# Final Mini Project (Practice Exercise)

To reinforce everything you've learned, you can practice by creating a small project.

Suggested steps:

- Initialize a Git repository.
- Create meaningful commits.
- Create and switch between feature branches.
- Merge completed features.
- Push the repository to GitHub.
- Write a clear `README.md`.
- Add a `.gitignore` file.
- Organize the repository structure.

> **Note:** This mini project is a recommended practice exercise, not a requirement. The goal is to apply the complete Git workflow in a real project.

---

# Commands Learned

```bash
git stash

git stash pop

git rebase <branch-name>

git cherry-pick <commit-hash>
```

---

# Summary

Today, you learned:

- How **Git Stash** temporarily saves unfinished work.
- The basic concept of **Git Rebase** and how it creates a cleaner commit history.
- How **Cherry-pick** copies a specific commit to another branch.
- The workflow professional developers follow when building software.
- The purpose of **Git Flow** and its branching strategy.
- How the complete Git and GitHub workflow fits together from creating a repository to releasing software.

---

# Biggest Takeaway

> **Git isn't a list of commands. It's a mindset for managing change and collaborating on software.**

Over the past twelve days, you've learned that Git is much more than a version control system. It helps developers experiment safely, track progress, collaborate efficiently, maintain clean project histories, and deliver software with confidence. Understanding *why* and *when* to use Git commands is far more valuable than simply memorizing them. This journey has provided a strong foundation for using Git and GitHub in real-world software development and continuing to grow as a developer.

