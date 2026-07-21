# Day 7 — Merging

> **Core Question:**  
> **How do different pieces of work come together?**

---

# Introduction

In the previous chapter, you learned how branches allow developers to work independently without affecting the main project.

But once a feature is complete, another question arises:

> **How do we bring those changes back into the main project?**

The answer is **Merging**.

Git allows developers to combine changes from one branch into another using a process called **merge**.

This makes it possible for multiple developers to work separately and later combine their work into a single project.

---

# Learning Objectives

By the end of this chapter, you will understand:

- What merging is
- Why merging is important
- Fast-Forward Merge
- Three-Way Merge
- Merge Commits
- Merge Conflicts
- Conflict Resolution
- Best practices for merging

---

# What is a Merge?

A **merge** is the process of combining the changes from one branch into another.

Most commonly, developers merge a **feature branch** into the **main** branch after the feature has been completed and tested.

For example:

```text
Before Merge

main
A ─── B

feature
     \
      C ─── D
```

After merging:

```text
main
A ─── B ─── C ─── D
```

Now the main branch includes all the work completed in the feature branch.

---

# Why Do We Need Merging?

Imagine you're developing a website.

You create a branch called:

```text
login-feature
```

After several commits, the login system is complete.

However, users only see the **main** branch.

To make the login feature part of the actual project, you need to merge the feature branch into **main**.

Without merging:

- The feature remains isolated.
- Other developers cannot use it.
- The main project never gets updated.

Merging combines completed work into the primary project.

---

# The Merge Command

Git uses the `git merge` command to combine branches.

Before merging, switch to the branch that should receive the changes.

Usually, this is the `main` branch.

```bash
git switch main
git merge feature-branch
```

Example:

```bash
git switch main
git merge login-feature
```

Git will merge the changes from **login-feature** into **main**.

---

# What Happens During a Merge?

Git compares the histories of both branches.

If there are no conflicting changes, Git combines them automatically.

The result is a single project that contains changes from both branches.

In many cases, the merge takes only a few seconds.

---

# Real-World Example

Imagine three developers working on different tasks.

```text
main

├── Home Page
├── About Page
```

Developer A creates:

```text
login-feature
```

Developer B creates:

```text
payment-feature
```

After both features are completed:

```text
login-feature ─────┐
                   │
payment-feature ───┼──► main
                   │
```

Git merges each completed feature into the **main** branch, allowing the project to grow safely and incrementally.

---

# Biggest Idea So Far

> **Branches allow developers to work separately, while merging brings everyone's work together into one project.**

# Fast-Forward Merge

A **Fast-Forward Merge** happens when the target branch has **not changed** since the new branch was created.

In this case, Git simply moves the branch pointer forward.

Example:

Before merge:

```text
main
A ─── B

feature
      \
       C ─── D
```

After merge:

```text
main
A ─── B ─── C ─── D
```

No extra merge commit is created because Git can simply "fast-forward" the `main` branch to the latest commit.

This is the simplest type of merge.

---

# When Does a Fast-Forward Merge Happen?

A Fast-Forward Merge is possible when:

- The `main` branch has no new commits.
- Only the feature branch contains additional commits.
- Git can move the `main` branch pointer directly to the latest commit.

This keeps the project history clean and linear.

---

# Three-Way Merge

A **Three-Way Merge** occurs when **both branches have new commits**.

Example:

```text
main
A ─── B ─── C

feature
      \
       D ─── E
```

Since both branches have progressed independently, Git cannot simply move the branch pointer.

Instead, Git combines the histories of both branches.

After merging:

```text
        D ─── E
       /       \
A ─── B ─── C ─── M
```

`M` is the **Merge Commit**.

Git uses three commits to perform this merge:

- The common ancestor
- The latest commit on `main`
- The latest commit on the feature branch

That's why it's called a **Three-Way Merge**.

---

# Merge Commit

A **Merge Commit** is a special commit created during a Three-Way Merge.

Unlike a normal commit, it has **two parent commits**:

- One from the target branch
- One from the branch being merged

The merge commit records that two separate lines of development have been combined.

This preserves the complete history of the project.

---

# Visualizing a Merge Commit

```text
main
A ─── B ─── C ─────── M
      \             /
       D ─── E ────
       feature
```

Here:

- `C` is the latest commit on `main`.
- `E` is the latest commit on `feature`.
- `M` combines both histories.

---

# How Git Chooses the Merge Type

Git automatically decides which merge to perform.

- If only the feature branch has new commits → **Fast-Forward Merge**
- If both branches have new commits → **Three-Way Merge**

Most of the time, Git handles this automatically without requiring any additional commands.

---

# Why Is This Useful?

These merge strategies allow developers to:

- Keep project history organized.
- Combine independent work safely.
- Preserve the history of every feature.
- Collaborate efficiently without losing changes.

Understanding the difference between Fast-Forward and Three-Way Merges makes it much easier to read a project's commit history and understand how development progressed.

# Merge Conflicts

A **Merge Conflict** occurs when Git cannot automatically combine changes from two branches.

This usually happens when the same part of a file has been modified differently in both branches.

Since Git doesn't know which version should be kept, it asks the developer to make the decision.

---

# Example of a Merge Conflict

Suppose two developers edit the same line in a file.

**On the `main` branch:**

```text
Welcome to our website!
```

**On the `feature` branch:**

```text
Welcome to our online store!
```

When Git tries to merge these branches, it cannot decide which version is correct.

Instead of guessing, Git stops the merge and reports a **merge conflict**.

---

# How Git Shows a Conflict

Git marks the conflicting section like this:

```text
<<<<<<< HEAD
Welcome to our website!
=======
Welcome to our online store!
>>>>>>> feature-branch
```

These markers help identify:

- The current branch's version (`HEAD`)
- The incoming branch's version
- The exact location of the conflict

The developer must manually edit the file and remove these markers.

---

# Resolving Merge Conflicts

Resolving a conflict usually involves these steps:

1. Open the conflicted file.
2. Review both versions of the code.
3. Decide which version to keep (or combine both).
4. Remove the conflict markers.
5. Save the file.
6. Stage the resolved file.

```bash
git add <file-name>
```

7. Complete the merge by creating a commit.

```bash
git commit
```

Once committed, the conflict is resolved and the merge is complete.

---

# Best Practices for Merging

To reduce merge conflicts and keep collaboration smooth:

- Merge branches regularly instead of waiting too long.
- Keep branches focused on one feature or bug fix.
- Write clear and meaningful commit messages.
- Pull the latest changes before starting new work.
- Communicate with teammates when working on related files.
- Test your changes before merging into the `main` branch.

Following these practices makes merges easier and project history cleaner.

---

# Commands Learned Today

```bash
git merge <branch-name>
git add <file-name>
git commit
```

---

# Summary

Today, you learned:

- What merging is and why it is important.
- How to merge one branch into another.
- The difference between **Fast-Forward Merge** and **Three-Way Merge**.
- What a **Merge Commit** is.
- Why merge conflicts occur.
- How to resolve merge conflicts.
- Best practices for keeping merges clean and manageable.

---

# Biggest Takeaway

> **Merge conflicts aren't mistakes—they're Git asking for your decision.**

Merge conflicts are a normal part of collaborative development. They occur because Git cannot determine which change should be kept. By understanding how merges and conflicts work, developers can confidently combine changes while maintaining a reliable project history.

---

# What's Next?

In **Day 8**, you'll explore **GitHub**, learn how remote repositories work, and understand how Git enables collaboration across different computers and teams.