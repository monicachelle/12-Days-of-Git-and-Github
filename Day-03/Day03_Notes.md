# Day 3 — Your First Repository

> **Core Question:**  
> **Where does Git actually start working?**

---

# Learning Objectives

By the end of this chapter, you will be able to:

- Understand what a Git repository is.
- Differentiate between Local and Remote repositories.
- Explain why repositories are the foundation of Git.
- Know where Git stores your project's history.
- Understand when Git starts tracking a project.

---

# Introduction

In **Day 1**, you learned **why Version Control exists**.

In **Day 2**, you learned **what Git is** and how it manages a project's history.

Now it's time to take the first practical step.

Before using commands like `git add` or `git commit`, Git needs a place to store your project's history.

That place is called a **repository**.

Everything you do in Git—from tracking files to creating commits—happens inside a repository.

---

# What is a Repository?

A **repository** (often called a **repo**) is a folder that Git uses to track and manage your project.

It stores:

- Your project files.
- The complete history of changes.
- Commit information.
- Branches.
- Configuration files.
- Everything Git needs to manage your project.

Think of a repository as your project's **home** inside Git.

Without a repository, Git has nothing to track.

---

# Why Do We Need a Repository?

Imagine writing a book.

You wouldn't just save random pages across different folders.

Instead, you'd keep everything in one place where every revision is organized and easy to access.

A Git repository works the same way.

It keeps your entire project's history organized, allowing Git to know:

- Which files belong to the project.
- What has changed.
- When the changes happened.
- Who made the changes.
- How the project has evolved over time.

Without a repository, Git cannot record or manage your project's history.

---

# Types of Repositories

Git mainly works with two types of repositories:

1. **Local Repository**
2. **Remote Repository**

Let's understand both.

---

# Local Repository

A **Local Repository** is stored on **your own computer**.

When you initialize Git in a project, Git creates a local repository inside that project folder.

This is where Git stores:

- Commit history.
- Branches.
- Project snapshots.
- Configuration.
- References.

Since it's stored locally, you can:

- Work without an internet connection.
- Create commits.
- Create branches.
- View project history.
- Restore previous versions.

Most Git operations happen inside the Local Repository.

> **Think of the Local Repository as your personal workspace where Git records every change you make.**

---

# Remote Repository

A **Remote Repository** is an online copy of your Local Repository.

It is hosted on platforms such as:

- GitHub
- GitLab
- Bitbucket

A Remote Repository is mainly used for:

- Backing up your project.
- Sharing your work.
- Collaborating with other developers.
- Synchronizing changes between different computers.

Unlike the Local Repository, it requires an internet connection to send or receive changes.

> **Think of the Remote Repository as the shared version of your project that everyone on the team can access.**

---

# Local Repository vs Remote Repository

| Local Repository | Remote Repository |
|------------------|-------------------|
| Stored on your computer | Stored on an online server |
| Works offline | Requires internet for synchronization |
| Used for daily development | Used for collaboration and backup |
| Stores complete project history | Stores a shared copy of the project |
| Created using `git init` | Hosted on platforms like GitHub |

---

# How They Work Together

A simple workflow looks like this:

```text
Your Computer
(Local Repository)
        │
   git push / git pull
        │
        ▼
GitHub
(Remote Repository)
```

You write code and save commits in your **Local Repository**.

When you're ready to share your work, you **push** those commits to the **Remote Repository**.

Similarly, you can **pull** changes made by others into your Local Repository.

---

# Key Takeaways

- A **repository** is where Git stores and manages your project.
- Every Git project starts with a repository.
- The **Local Repository** lives on your computer and stores the complete project history.
- The **Remote Repository** is an online copy used for collaboration and backup.
- Most Git operations happen locally, making Git fast and reliable.

---

# Initializing Your First Git Repository

Now that you know what a repository is, the next step is to create one.

Git doesn't automatically start tracking a folder on your computer.

You need to tell Git:

> **"This folder is now a Git repository."**

That's where the `git init` command comes in.

---

# What Does "Initialize" Mean?

To **initialize** means to prepare something for its first use.

When you run:

```bash
git init
```

Git prepares your project folder to be tracked by creating a hidden folder called **`.git`**.

From that moment, Git starts monitoring your project and is ready to record changes.

> **In simple terms, `git init` is the command that tells Git to start tracking your project.**

---

# Creating Your First Repository

Follow these steps to create your first Git repository.

### Step 1: Create a Project Folder

For example:

```text
MyProject/
```

Open this folder in your terminal or command prompt.

---

### Step 2: Initialize Git

Run:

```bash
git init
```

If successful, you'll see a message similar to:

```text
Initialized empty Git repository in /MyProject/.git/
```

Congratulations! 🎉

Your folder is now a Git repository.

---

# What Happens After `git init`?

At first glance, nothing seems to change.

Your project folder still looks the same.

However, Git has quietly created a hidden folder called:

```text
.git
```

This folder is the heart of your Git repository.

It stores everything Git needs to track and manage your project.

---

# The Hidden `.git` Folder

The **`.git`** folder is automatically created when you run `git init`.

It contains all the internal data Git uses to manage your repository.

Although it's hidden by default, you can view it by enabling hidden files in your operating system.

A simplified view looks like this:

```text
MyProject/
│
├── .git/
├── index
├── config
├── HEAD
├── objects/
├── refs/
└── Your Project Files
```

You don't need to understand every file right now.

What's important is knowing that **this folder contains the entire history and configuration of your Git repository.**

---

# What Does the `.git` Folder Store?

The `.git` folder stores many important things, including:

- Commit history
- Branch information
- References
- Repository configuration
- Staged changes
- Project snapshots
- Metadata required by Git

In other words, it's Git's **database**.

Without the `.git` folder, Git has no memory of your project.

---

# Why Is the `.git` Folder Important?

Imagine writing a diary.

The notebook contains every entry you've ever written.

If the notebook is lost, your history is gone.

The `.git` folder works the same way.

It contains your project's complete history.

If you accidentally delete the `.git` folder:

- Git will stop tracking your project.
- Your commit history will be lost.
- Branches and repository information will disappear.

Your project files will still exist, but Git will no longer recognize the folder as a repository.

---

# Should You Modify the `.git` Folder?

**No.**

The `.git` folder is managed entirely by Git.

You should never edit, rename, or delete files inside it manually.

Doing so can corrupt your repository and cause Git to behave unexpectedly.

Instead, always use Git commands to manage your repository.

---

# Visualizing What `git init` Does

Before initialization:

```text
MyProject/
├── index.html
├── style.css
└── script.js
```

After running `git init`:

```text
MyProject/
├── .git/
├── index.html
├── style.css
└── script.js
```

The only visible change is the addition of the hidden `.git` folder—but this single folder transforms your project into a Git repository.

---

# Commands Learned Today

| Command | Purpose |
|---------|---------|
| `git init` | Initializes a new Git repository in the current folder. |

---

# Key Takeaways

- Git doesn't track a folder until you initialize it.
- The `git init` command creates a new Git repository.
- Initializing a repository creates a hidden `.git` folder.
- The `.git` folder stores your repository's history, configuration, and metadata.
- Never edit or delete the `.git` folder manually.

---

# Git Status — Your Best Friend

As you work on a project, files are constantly changing.

You may create new files, edit existing ones, or delete files you no longer need.

So, how does Git know what's happening?

The answer is the `git status` command.

It is one of the most frequently used Git commands because it tells you the **current state of your repository**.

---

# What is `git status`?

The `git status` command displays the current status of your Git repository.

It tells you:

- Which files are being tracked.
- Which files have been modified.
- Which files are staged.
- Which files are untracked.
- Whether your working directory is clean.

Simply put, it answers the question:

> **"What's happening in my project right now?"**

---

# Why is `git status` Your Best Friend?

Imagine writing an assignment.

You've edited several files but can't remember:

- Which files did I change?
- Did I save them?
- Are they ready to commit?

Instead of guessing, you can simply run:

```bash
git status
```

Git immediately tells you the current state of every file.

That's why many developers run `git status` multiple times while working.

It's a quick way to avoid mistakes before creating a commit.

---

# Understanding the Git File Lifecycle

Every file in Git moves through a series of states.

Understanding these states is one of the most important concepts in Git.

The complete lifecycle looks like this:

```text
Untracked
    │
    ▼
Tracked
    │
    ▼
Modified
    │
    ▼
Staged
    │
    ▼
Committed
```

Let's understand each state.

---

# 1. Untracked

An **Untracked** file is a file that Git has never seen before.

For example, if you create a new file:

```text
notes.txt
```

Git doesn't automatically track it.

Running `git status` will show it as an **Untracked file**.

At this stage:

- The file exists in your project.
- Git knows the file is there.
- Git is **not yet tracking** it.

---

# 2. Tracked

A file becomes **Tracked** once you tell Git to include it in the repository.

After adding the file to Git, it officially becomes part of the project.

From this point onward, Git watches the file for future changes.

Think of this as Git saying:

> "I'll keep an eye on this file from now on."

---

# 3. Modified

Suppose you edit a tracked file.

Git immediately notices that the file is different from the last saved version.

The file now enters the **Modified** state.

At this stage:

- Git knows the file has changed.
- The changes are **not yet ready** to be committed.

---

# 4. Staged

Before creating a commit, Git gives you a chance to review and choose which changes should be included.

When you move a modified file to the **Staging Area**, it enters the **Staged** state.

This means:

> "These are the changes I want to save in my next commit."

The Staging Area acts like a preparation zone before creating a snapshot of your project.

---

# 5. Committed

Once the staged changes are saved, Git creates a **commit**.

A commit is a permanent snapshot of your project at a specific point in time.

After committing:

- Git records the changes.
- The project's history is updated.
- The Working Directory becomes clean again (unless there are new changes).

Each commit becomes part of your project's timeline and can be revisited whenever needed.

---

# Visualizing the Lifecycle

```text
Create File
      │
      ▼
 Untracked
      │
      ▼
  Add to Git
      │
      ▼
   Tracked
      │
      ▼
 Edit File
      │
      ▼
  Modified
      │
      ▼
 Stage Changes
      │
      ▼
   Staged
      │
      ▼
 Create Commit
      │
      ▼
 Committed
```

This is the journey every file follows in Git.

---

# Real-World Example

Imagine you're writing a report.

- You create a new document → **Untracked**
- You decide it's part of your project → **Tracked**
- You edit the document → **Modified**
- You review the changes and mark them as ready → **Staged**
- You save the final version in your project history → **Committed**

Git follows the same process for every file in your repository.

---

# Commands Learned Today

| Command | Purpose |
|---------|---------|
| `git status` | Shows the current state of your repository and files. |

---

# Key Takeaways

- `git status` tells you exactly what's happening in your repository.
- Every file moves through a lifecycle before becoming part of your project's history.
- The five file states are:
  1. Untracked
  2. Tracked
  3. Modified
  4. Staged
  5. Committed
- Understanding the file lifecycle makes Git much easier to use.

---

# Commands Learned Today

| Command | Purpose |
|---------|---------|
| `git init` | Initializes a new Git repository in the current directory. |
| `git status` | Displays the current state of the repository and its files. |

---

# Biggest Takeaway

> **Git always knows the current state of your project.**

Once a folder becomes a Git repository, Git continuously keeps track of what's happening inside it. Whether you've created a new file, modified an existing one, or prepared changes for a commit, Git can always tell you the exact state of your project.

---

# Chapter Summary

Today, you took your first practical step with Git by creating a repository.

You learned that a **repository** is the place where Git stores your project's history and manages all version control information. Every Git project begins with a repository, which can exist locally on your computer or remotely on platforms like GitHub.

Next, you initialized your first repository using the `git init` command. This created a hidden **`.git`** folder—the heart of every Git repository—which stores commit history, configuration, branches, and all the metadata Git needs.

You also explored one of Git's most useful commands, **`git status`**, which helps you understand the current state of your repository at any time.

Finally, you learned the **Git File Lifecycle**, understanding how every file moves through different states before becoming part of your project's history.

---

# Quick Revision

### What is a Repository?

A repository (repo) is a project folder that Git uses to track files and maintain their complete history.

---

### Types of Repositories

- **Local Repository** – Stored on your computer and used for day-to-day development.
- **Remote Repository** – Hosted online (e.g., GitHub) for collaboration and backup.

---

### How Do You Start Tracking a Project?

Use the following command:

```bash
git init
```

This initializes a Git repository and creates the hidden `.git` folder.

---

### What is the `.git` Folder?

The `.git` folder is Git's internal database.

It stores:

- Commit history
- Branches
- Configuration
- References
- Repository metadata

Without this folder, Git cannot track your project.

---

### Why is `git status` Important?

The `git status` command tells you:

- Which files are new.
- Which files have changed.
- Which files are staged.
- Whether your repository is clean.

It's the quickest way to understand what's happening in your project.

---

### Git File Lifecycle

Every file moves through these states:

```text
Untracked
    │
    ▼
Tracked
    │
    ▼
Modified
    │
    ▼
Staged
    │
    ▼
Committed
```

Understanding this lifecycle is essential because almost every Git command interacts with one of these file states.

---

# Self-Check

Try answering these questions without referring back to the notes.

1. What is a Git repository?
2. What is the difference between a Local Repository and a Remote Repository?
3. Which command creates a new Git repository?
4. What is the purpose of the hidden `.git` folder?
5. Why should you avoid modifying the `.git` folder manually?
6. What information does `git status` display?
7. Why is `git status` often called your "best friend"?
8. List the five stages in the Git File Lifecycle.
9. What happens when a file is in the **Modified** state?
10. What is the purpose of the **Staging Area** before creating a commit?

---

# Key Terms

| Term | Meaning |
|------|---------|
| **Repository (Repo)** | A Git-managed project folder that stores files and their complete history. |
| **Local Repository** | The repository stored on your own computer. |
| **Remote Repository** | An online copy of the repository used for sharing and collaboration. |
| **`git init`** | Command used to initialize a new Git repository. |
| **`.git` Folder** | Hidden folder containing Git's history, configuration, branches, and metadata. |
| **`git status`** | Command that displays the current state of the repository. |
| **Untracked** | A new file that Git is not yet tracking. |
| **Tracked** | A file that Git is monitoring for changes. |
| **Modified** | A tracked file that has been changed since the last commit. |
| **Staged** | Changes selected and prepared for the next commit. |
| **Committed** | A snapshot of the project saved permanently in the repository's history. |

---

# What's Next?

In **Day 4**, you'll create your **first commit** and learn how Git permanently saves your work.

You'll explore:

- Why commits are called snapshots
- The `git add` command
- The `git commit` command
- Writing meaningful commit messages
- Viewing commit history with `git log`

By the end of Day 4, you'll have created your first version of a project and understood how Git builds a timeline of changes.

---
**End of Day 3**