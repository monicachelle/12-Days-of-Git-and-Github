# Day 8 — Undoing Mistakes

> **Core Question:**  
> **What if I mess something up?**

---

# Introduction

While working on a project, mistakes are inevitable.

You might:

- Edit the wrong file.
- Delete important code.
- Commit something by accident.
- Want to undo recent changes.
- Need to recover an older version of your project.

At first, these situations can seem stressful.

But one of Git's greatest strengths is that it provides tools to safely undo changes and recover your work.

Today's lesson explores those tools and helps answer an important question:

> **What if I make a mistake?**

The good news is that Git is designed with recovery in mind.

---

# Learning Objectives

By the end of this chapter, you will understand:

- How to restore files
- Different types of Git reset
  - Soft Reset
  - Mixed Reset
  - Hard Reset
- How to revert a commit
- How to amend the latest commit
- How to recover deleted work
- The basic idea of Detached HEAD

---

# Why Does Git Provide Undo Commands?

Imagine you're working on a project and accidentally:

- Delete an important file.
- Commit unfinished code.
- Stage the wrong files.
- Modify something you didn't intend to change.

Without version control, recovering these mistakes could be difficult.

Git provides several undo commands because different situations require different solutions.

Some commands only undo changes in your working directory.

Others undo commits.

Some preserve your work, while others permanently discard it.

Understanding when to use each command is an important Git skill.

---

# Restore

The **git restore** command is used to discard changes made to files in your **Working Directory**.

It restores a file to its last committed state.

Syntax:

```bash
git restore <file-name>
```

Example:

```bash
git restore index.html
```

If `index.html` has uncommitted changes, Git replaces it with the version from the latest commit.

---

# When Should You Use Restore?

Use `git restore` when:

- You accidentally edit a file.
- You want to discard local changes.
- The changes have **not** been committed.

For example:

You accidentally delete a few lines from a file.

Instead of fixing everything manually, you can restore the file to its last committed version.

---

# Important Note About Restore

The `git restore` command only affects **uncommitted** changes.

It does **not** remove commits from your Git history.

Think of it as:

> "Undo my recent edits."

rather than

> "Undo my commits."

---

# What Happens Internally?

Before using `git restore`:

```text
Working Directory

Modified File
```

After using:

```text
Working Directory

Matches Last Commit
```

Your project returns to the last committed version of that file.

---

# Introduction to Reset

Sometimes, simply restoring a file isn't enough.

What if you've already created a commit?

In that case, Git provides another command:

```bash
git reset
```

Unlike `git restore`, **git reset** can move the current branch back to an earlier commit.

Depending on how it's used, it can:

- Keep your changes.
- Unstage your changes.
- Remove your changes completely.

This is why `git reset` has different modes.

---

# The Three Reset Modes

Git supports three commonly used reset modes:

- **Soft Reset**
- **Mixed Reset**
- **Hard Reset**

Each mode affects your project differently.

Understanding the difference between them is very important because some reset operations can permanently discard changes.

---

# Biggest Idea So Far

> **Git doesn't just track your work—it also gives you powerful ways to safely recover from mistakes.**

# Soft Reset

A **Soft Reset** moves the current branch back to a previous commit **without deleting your changes**.

The commits are removed from the history, but all your changes remain **staged**.

Syntax:

```bash
git reset --soft <commit-hash>
```

Example:

```bash
git reset --soft HEAD~1
```

This moves the branch back by one commit while keeping all the changes in the Staging Area.

---

# What Happens in a Soft Reset?

Before:

```text
Working Directory   ✓
Staging Area        ✓
Commit History

A ─── B ─── C (HEAD)
```

After:

```text
Working Directory   ✓
Staging Area        ✓
Commit History

A ─── B (HEAD)
```

Commit **C** is removed, but all its changes remain staged.

---

# When Should You Use Soft Reset?

Use a Soft Reset when:

- You committed too early.
- You want to combine multiple commits.
- You need to edit the commit message before committing again.

No work is lost.

---

# Mixed Reset

A **Mixed Reset** moves the branch back to an earlier commit and **unstages** all the changes.

The changes remain in your working directory, but they are no longer staged.

This is the **default** mode of `git reset`.

Syntax:

```bash
git reset --mixed <commit-hash>
```

or simply

```bash
git reset <commit-hash>
```

Example:

```bash
git reset HEAD~1
```

---

# What Happens in a Mixed Reset?

Before:

```text
Working Directory   ✓
Staging Area        ✓
Commit History

A ─── B ─── C
```

After:

```text
Working Directory   ✓
Staging Area        Empty
Commit History

A ─── B
```

The commit disappears.

Your changes remain, but you'll need to stage them again before committing.

---

# When Should You Use Mixed Reset?

Use a Mixed Reset when:

- You committed the wrong files.
- You want to reorganize your next commit.
- You need to review your changes before staging them again.

This is one of the most commonly used reset modes.

---

# Hard Reset

A **Hard Reset** moves the branch back to a previous commit **and deletes all changes after that commit**.

It affects:

- Commit History
- Staging Area
- Working Directory

Syntax:

```bash
git reset --hard <commit-hash>
```

Example:

```bash
git reset --hard HEAD~1
```

---

# What Happens in a Hard Reset?

Before:

```text
Working Directory   ✓
Staging Area        ✓
Commit History

A ─── B ─── C
```

After:

```text
Working Directory

Matches Commit B

Commit History

A ─── B
```

Everything introduced in commit **C** is removed.

---

# Warning About Hard Reset

Unlike Soft and Mixed Reset, a Hard Reset **discards changes**.

If those changes haven't been backed up elsewhere, recovering them may be difficult.

For this reason, developers use `git reset --hard` carefully.

---

# Comparing Reset Modes

| Reset Mode | Commit History | Staging Area | Working Directory |
|------------|----------------|--------------|-------------------|
| Soft | Moves back | Keeps changes staged | Keeps changes |
| Mixed | Moves back | Unstages changes | Keeps changes |
| Hard | Moves back | Clears staging | Deletes changes |

---

# Choosing the Right Reset

Ask yourself:

**Do I want to keep my work?**

- Yes, and keep it staged → **Soft Reset**
- Yes, but unstage it → **Mixed Reset**
- No, remove everything → **Hard Reset**

---

# Key Takeaway

> **All reset modes move the branch pointer back, but they differ in what happens to your staged and working directory changes.**

# Revert

Sometimes, you may want to undo a commit that has already been shared with others.

Instead of deleting the commit from history, Git allows you to create a **new commit** that reverses its changes.

This is done using the **git revert** command.

Syntax:

```bash
git revert <commit-hash>
```

Example:

```bash
git revert HEAD
```

This creates a new commit that undoes the changes introduced by the latest commit.

---

# When Should You Use Revert?

Use `git revert` when:

- The commit has already been pushed to a remote repository.
- Other developers may have pulled the commit.
- You want to preserve the project's history.
- You need to safely undo changes without rewriting history.

Unlike `git reset`, **revert never deletes commits**.

Instead, it records another commit that reverses the previous one.

---

# Reset vs Revert

Although both commands undo changes, they work differently.

| Command | What It Does | Best Used When |
|----------|--------------|----------------|
| `git reset` | Moves the branch pointer backward | Undoing local commits |
| `git revert` | Creates a new commit that reverses changes | Undoing shared commits |

A simple way to remember:

- **Reset** rewrites history.
- **Revert** preserves history.

---

# Amend Commit

Sometimes you realize immediately after committing that:

- You forgot to include a file.
- Your commit message contains a typo.
- You need to make one small correction.

Instead of creating another commit, Git lets you **modify the most recent commit** using:

```bash
git commit --amend
```

Example:

```bash
git commit --amend
```

Git opens your editor so you can update the commit message or include newly staged files.

---

# When Should You Use Amend?

Use `git commit --amend` when:

- You need to fix the latest commit.
- You forgot to stage a file.
- You want to improve the commit message.

It helps keep your commit history clean by avoiding unnecessary commits for small corrections.

> **Note:** Avoid amending commits that have already been pushed to a shared repository, as it rewrites commit history.

---

# Recovering Deleted Work

One of Git's biggest advantages is that many deleted changes can still be recovered.

For example, you may accidentally:

- Delete a file.
- Remove a commit.
- Perform a reset.

In many cases, Git still remembers previous commits.

If the work was committed, it is usually possible to recover it using Git's history.

This is why developers often say:

> **"Git rarely loses committed work."**

Understanding Git's history makes recovering mistakes much easier.

---

# Detached HEAD (Basic Idea)

Normally, **HEAD** points to the latest commit on the current branch.

Example:

```text
main

A ─── B ─── C (HEAD)
```

Sometimes, you may checkout a specific commit instead of a branch.

Example:

```bash
git checkout a1b2c3d
```

Now:

```text
A ─── B ─── C

      ↑
     HEAD
```

HEAD is no longer attached to any branch.

This state is called a **Detached HEAD**.

---

# Why Does Detached HEAD Matter?

In a Detached HEAD state:

- You can view older versions of your project.
- You can test previous commits.
- New commits won't belong to any branch unless you create one.

For beginners, it's enough to remember:

> **Detached HEAD means you're viewing a specific commit instead of working on a branch.**

---

# Commands Learned Today

```bash
git restore <file>

git reset --soft <commit>

git reset --mixed <commit>

git reset --hard <commit>

git revert <commit>

git commit --amend
```

---

# Summary

Today, you learned:

- How to discard local changes using `git restore`.
- The differences between **Soft**, **Mixed**, and **Hard Reset**.
- When to use **git revert** instead of **git reset**.
- How to modify the latest commit using `git commit --amend`.
- The basic idea behind recovering deleted work.
- What a **Detached HEAD** state is and when it occurs.

---

# Biggest Takeaway

> **Git gives confidence because mistakes are recoverable.**

Whether you've edited the wrong file, created an incorrect commit, or need to undo recent changes, Git provides multiple tools to recover safely. Understanding the right command for each situation makes version control much less intimidating and encourages developers to experiment without fear.

---

# What's Next?

In **Day 9**, you'll explore **Remote Repositories and GitHub**, learning how to connect your local repository to GitHub, push your work, pull updates, and collaborate with others using remote repositories.

