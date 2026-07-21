# Day 6 — Branching

> **Core Question:**  
> **How do developers work without breaking the main project?**

---

# Introduction

As projects grow, developers constantly add new features, fix bugs, and experiment with ideas.

But this raises an important question:

> **How can developers make changes without affecting the stable version of the project?**

Imagine working on a website that thousands of users access every day.

If you directly modify the main project and something goes wrong, the entire application could stop working.

Git solves this problem using **Branches**.

Branches allow developers to work on new features or fixes independently without disturbing the main project.

Once the work is complete and tested, it can be merged back into the main branch.

---

# Learning Objectives

By the end of this chapter, you will understand:

- Why branches exist
- What the Main Branch is
- What a Feature Branch is
- How to create branches
- How to switch between branches
- How branches are visualized
- How Git enables parallel development

---

# Why Do Branches Exist?

Without branches, every developer would work directly on the same version of the project.

This would create several problems:

- New features could break existing functionality.
- Bugs could affect the stable version.
- Multiple developers could overwrite each other's work.
- Experimenting with ideas would become risky.

Branches solve these problems by creating **independent lines of development**.

Each branch acts like a separate workspace where changes can be made safely.

The main project remains unaffected until those changes are ready.

---

# Real-World Example

Imagine a team building an online shopping website.

One developer is adding a payment system.

Another is redesigning the homepage.

A third is fixing a login bug.

If everyone edits the same files directly, conflicts and bugs become much more likely.

Instead, each developer creates their own branch.

```text
Main Project

├── Payment Feature Branch
├── Homepage Redesign Branch
└── Login Bug Fix Branch
```

Everyone works independently.

When their work is complete, the changes are merged into the main project.

This is how most professional software teams use Git.

---

# What is a Branch?

A **branch** is an independent line of development within a Git repository.

It allows you to work on changes without affecting other branches.

Think of a branch as a copy of your project where you can safely experiment.

While you're working on one branch, the other branches remain unchanged.

This makes development much safer and more organized.

---

# The Main Branch

When a Git repository is created, Git starts with a default branch.

Today, this default branch is usually called:

```text
main
```

The **main branch** contains the stable, working version of the project.

It represents the version that is ready for use or deployment.

Developers generally avoid making experimental changes directly on the main branch.

Instead, they create separate branches for new work.

---

# Why Protect the Main Branch?

Keeping the main branch stable offers several benefits:

- Prevents unfinished work from affecting users.
- Makes collaboration safer.
- Reduces the risk of introducing bugs.
- Maintains a reliable version of the project.

For this reason, many teams only merge tested code into the main branch.

---

# Biggest Idea So Far

> **Branches let developers experiment freely without putting the main project at risk.**

# Feature Branch

A **Feature Branch** is a branch created specifically to develop a new feature or fix a bug.

Instead of making changes directly on the **main** branch, developers create a separate branch for each task.

Examples:

```text
main
│
├── login-feature
├── payment-system
├── dark-mode
└── bug-fix-navbar
```

Each feature is developed independently.

Once it's completed and tested, it can be merged back into the main branch.

---

# Benefits of Feature Branches

Using feature branches helps developers:

- Work safely without affecting the main project.
- Experiment with new ideas.
- Fix bugs independently.
- Develop multiple features simultaneously.
- Keep the project organized.

This workflow is widely used in professional software development.

---

# Creating a Branch

Git provides the `git branch` command to create a new branch.

Syntax:

```bash
git branch <branch-name>
```

Example:

```bash
git branch login-feature
```

This creates a new branch called **login-feature**.

However, creating a branch does **not** automatically switch you to it.

You remain on your current branch until you explicitly switch.

---

# Viewing Branches

To see all branches in a repository, use:

```bash
git branch
```

Example:

```text
* main
  login-feature
  dark-mode
```

The `*` symbol indicates your **current branch**.

In this example, you're currently working on the **main** branch.

---

# Switching Branches

After creating a branch, you need to switch to it before making changes.

Modern Git uses:

```bash
git switch <branch-name>
```

Example:

```bash
git switch login-feature
```

Older versions of Git commonly use:

```bash
git checkout <branch-name>
```

Both commands allow you to move from one branch to another.

---

# Creating and Switching in One Command

Git also provides a shortcut.

Using `git checkout`:

```bash
git checkout -b login-feature
```

Or with the newer command:

```bash
git switch -c login-feature
```

These commands:

- Create a new branch.
- Immediately switch to it.

This is the most common workflow when starting a new feature.

---

# What Happens When You Switch Branches?

Each branch maintains its own history.

Example:

```text
main
│
├── Home Page
├── About Page

login-feature
│
├── Home Page
├── About Page
└── Login Page
```

When you're on **main**, the login page doesn't exist.

After switching to **login-feature**, the login page appears because that branch contains additional work.

Git automatically changes your project files to match the selected branch.

---

# Working on Different Features

Imagine you're developing a portfolio website.

Instead of doing everything on the main branch:

```text
main

Add Home Page
Add Contact Form
Add Dark Mode
Fix Navbar
```

You create separate branches:

```text
main
│
├── contact-form
├── dark-mode
└── navbar-fix
```

Each feature remains isolated until it's ready.

This keeps development organized and reduces the risk of introducing bugs.

---

# Key Takeaway

> **A branch is an isolated workspace where you can safely develop new features or fix bugs without affecting the main project.**

# Branch Visualization

One of the best ways to understand branches is by visualizing them.

Imagine the project's history as a straight road.

When you create a branch, Git creates a new path from your current position.

Example:

```text
main
A ─── B ─── C
             \
              D ─── E
         feature-login
```

- **A, B, C** are commits on the `main` branch.
- A new branch, **feature-login**, is created from commit **C**.
- New commits (**D** and **E**) belong only to the feature branch.
- The `main` branch remains unchanged.

This allows developers to work independently without affecting the stable project.

---

# Multiple Branches

A project can have many branches at the same time.

Example:

```text
                 login-feature
                /
A ─── B ─── C ─
                \
                 payment-feature
                  \
                   dark-mode
```

Each branch focuses on a different task.

For example:

- `login-feature` → Add user authentication
- `payment-feature` → Integrate payment gateway
- `dark-mode` → Add dark theme

All these branches can be developed simultaneously.

---

# Parallel Development

One of Git's greatest strengths is **Parallel Development**.

Instead of waiting for one feature to finish before starting another, developers can work on multiple tasks simultaneously.

Imagine a team with three developers:

```text
Developer 1 → login-feature

Developer 2 → payment-feature

Developer 3 → bug-fix-navbar
```

Each developer works on their own branch.

No one interferes with another developer's work.

Once a feature is complete and tested, it can be merged into the `main` branch.

This makes teamwork faster, safer, and more organized.

---

# Why Parallel Development Matters

Without branches:

- Developers would edit the same files.
- Bugs could reach the main project.
- Conflicts would become common.
- Testing would be difficult.

With branches:

- Features remain isolated.
- The main branch stays stable.
- Teams can work independently.
- Code reviews become easier.
- New ideas can be tested without risk.

This workflow is one of the main reasons Git is widely used in software development.

---

# Best Practices

When working with branches:

- Create a new branch for every feature or bug fix.
- Keep the `main` branch stable.
- Give branches meaningful names.

Examples:

```text
login-feature
payment-system
bugfix-navbar
dark-mode
update-readme
```

Avoid names like:

```text
branch1
test
new
temp
```

Meaningful names make collaboration much easier.

---

# Commands Learned Today

```bash
git branch
git switch
git switch -c <branch-name>
git checkout
git checkout -b <branch-name>
```

---

# Summary

Today, you learned:

- Why branches exist
- What the `main` branch represents
- What a feature branch is
- How to create branches using `git branch`
- How to switch branches using `git switch` and `git checkout`
- How branches are visualized
- How Git enables parallel development
- Why professional teams rely on branches for safe collaboration

---

# Biggest Takeaway

> **Branches allow safe experimentation.**

Instead of making changes directly to the main project, developers create separate branches where they can build features, fix bugs, and test ideas without affecting the stable version.

Branches make Git powerful because they enable multiple developers to work on different parts of the same project simultaneously while keeping the main branch clean, stable, and reliable.

---

# What's Next?

In **Day 7**, you'll learn how to **merge branches**, bringing completed work back into the `main` branch, and understand how Git combines changes from different branches into a single project history.