# GIT GUIDE

**Author:** Alex Luczi
**Date:** 02-04-2006

---

## Table of Contents
1. [About GIT](#about-git)
2. [General Commands](#general-commands)
3. [Using Branches](#using-branches)
4. [Handling Merge Conflicts](#handling-merge-conflicts)

---

## About GIT

Git is a distributed version control system designed to track changes in source code and other files. It enables developers to review modifications, collaborate on the same project, and safely manage different development directions (branches).

### When should you use Git?
- When multiple people are working on a project and tracking changes and reversions is important.
- To make the development process more transparent, secure, and traceable.
- To separate different development directions (feature, bugfix, release).
- To easily share, archive, or publish your project.

### Remote Git Repository Managers

- **Git (self-hosted):**
  - *Advantage:* Full control, customizable, can run on private servers.
  - *Disadvantage:* Requires server operation and maintenance, fewer extra features.
- **GitHub:**
  - *Advantage:* Easy to use, advanced collaboration tools (pull request, issue, actions), large community, free public hosting.
  - *Disadvantage:* Limited free options for private projects, data stored on external servers.
- **GitLab:**
  - *Advantage:* Similar to GitHub, but can be self-hosted, advanced CI/CD support.
  - *Disadvantage:* Some features are paid in the cloud version, self-hosted requires maintenance.
- **Bitbucket:**
  - *Advantage:* Free private repositories, Jira integration, optimized for teamwork.
  - *Disadvantage:* Smaller community, some advanced features only in paid plans.

Choosing the right remote repository manager depends on your project's needs, team size, and required features. For open-source, public projects, GitHub is often the first choice, while for company, private, or self-hosted projects, GitLab or a self-hosted Git server may be ideal.

---

## General Commands

| Command | Description |
|---------|------------|
| **Repository Initialization & Remote Setup** | |
| git init | Initialize a new Git repository in the current directory. |
| ssh user@server "git init --bare /path/to/repo.git" | Create a bare repository on a remote server via SSH for central storage. |
| gh repo create <repo-name> --public | Create a new public repository on GitHub using the GitHub CLI. |
| gh repo create <repo-name> --private | Create a new private repository on GitHub using the GitHub CLI. |
| glab repo create <repo-name> --public | Create a new public repository on GitLab using the GitLab CLI. |
| glab repo create <repo-name> --private | Create a new private repository on GitLab using the GitLab CLI. |
| git remote add origin <remote-repo-URL> | Add a remote repository named origin to link the project. |
| git clone <repo-url> | Clone an existing repository from the given URL. |
| git fetch | Download the latest changes from the remote repository without merging. |
| **Status & Inspection** | |
| git status | View the current working directory status (modified, added, deleted files) or files in conflict. |
| git log | View commit history in chronological order. |
| git diff | View changes before committing or details of conflicts. |
| **Staging & Committing** | |
| git add <file-name> | Add the specified file to the staging area (for the next commit) or after resolving a conflict. |
| git add . | Add all modified and new files to the staging area. |
| git commit -m "<commit message>" | Finalize changes in the staging area into a commit with a short message. |
| git commit | Finalize the merge after resolving conflicts. |
| git reset --hard <commit hash> | Reset the repository to a previous commit (all changes lost). |
| git rm <file-name> | Remove a file from the repository and working directory. |
| git tag <tag-name> | Create a tag for a specific commit (e.g., for a release). |
| git restore --staged <file-name> | Remove a file from the staging area if you want to resolve the conflict again. |
| **Branching & Merging** | |
| git branch <branch-name> | Create a new branch with the given name. |
| git branch | List all local branches. |
| git branch -vv | List branches with detailed information, including remote status. |
| git branch --set-upstream-to=origin/<remote-branch-name> | Link a local branch to a remote branch (set upstream). |
| git checkout -b <new-branch-name> | Create and switch to a new branch. |
| git checkout <existing-branch-name> | Switch to the specified existing branch. |
| git merge <branch-name> | Merge changes from another branch into the current branch. |
| git rebase <branch-name> | Move commits from one branch onto another (advanced operation). |
| git push -u origin <branch-name> | Push a local branch to the remote repository and set upstream. |
| git push | Push all local commits to the remote repository. |
| git pull | Download and merge the latest changes from the remote repository. |
| **Stash** | |
| git stash | Temporarily save changes in the working directory without committing. |
| git stash pop | Restore the last stashed changes to the working directory. |
| **Merge Conflict Resolution** | |
| git mergetool | Use an external tool to resolve merge conflicts. |
| git checkout --ours <file-name> | Keep the current branch's version of a conflicted file. |
| git checkout --theirs <file-name> | Keep the incoming branch's version of a conflicted file. |

---

## Using Branches

Branches allow you to work on different development directions independently, without risking the main (main/master) branch. This is especially useful for developing new features, fixing bugs, or experimenting.

### The Role of the master (main) Branch
The master (or main) branch is the main branch of the project, always containing the most stable, release-ready code. Only tested, approved changes should be merged here. It is recommended to protect the master branch so that only reviewed merges (e.g., pull requests) can be added.

### The Role of the dev Branch
The dev (develop) branch is the main development branch where active development takes place. Feature, bugfix, or hotfix branches are merged here. The dev branch allows for the integration and testing of various developments before merging them into the master branch. The dev branch should be regularly synchronized with the master branch to stay up to date.

### When should you use a branch?
- When developing a new feature (feature)
- When fixing a bug (bugfix/hotfix)
- For experimental development (experiment)
- For documentation or minor isolated changes

### Branch Naming Conventions
- **feature/<descriptive-name>** – New feature development (e.g., feature/user-login)
- **bugfix/<descriptive-name>** – Bug fix (e.g., bugfix/login-error)
- **hotfix/<descriptive-name>** – Urgent fix (e.g., hotfix/quick-fix)
- **experiment/<descriptive-name>** – Experimental development (e.g., experiment/new-algorithm)
- **doc/<descriptive-name>** – Documentation changes (e.g., doc/readme-update)

Names should be short but descriptive, with words separated by hyphens. Avoid accented characters and spaces.

### General Recommendations
- Always create new branches from the main (main/master) or dev branch.
- One branch should correspond to one task/feature.
- After finishing, merge into the dev branch, then merge dev into master.
- Regularly synchronize your branch with the remote repository (push/pull).
- Use pull requests (merge requests) to review and merge changes.

Proper use of branches makes development more transparent and secure, especially in teamwork.

---

## Handling Merge Conflicts

A merge conflict occurs when two or more developers modify the same file, especially the same line, on different branches and then try to merge those changes (during merge or rebase). In such cases, Git cannot automatically decide which version to keep, so the user must resolve the conflict.

### Why do merge conflicts occur?
- Multiple people work on the same file and modify the same or nearby lines.
- A file is deleted in one branch and modified in another.
- The same file or line is edited differently on different branches.

### How to handle merge conflicts?
1. Git notifies you if a merge conflict occurs (e.g., during merge or rebase).
2. Special markers (<<<<<<<, =======, >>>>>>>) appear in the conflicted files, showing the different versions.
3. The developer must manually choose or merge the appropriate code sections.
4. After resolving the conflict, add the file to the staging area (`git add <file-name>`) and finalize the merge (`git commit`).
5. You can also use helper tools, e.g., `git mergetool`.

### How to avoid merge conflicts?
- Frequently pull the latest changes from the remote repository before starting work.
- Make small, well-defined changes and commit often.
- Communicate with your team to avoid parallel changes to the same part of the code.
- Use feature branches and merge completed work as soon as possible.
- Avoid large, sweeping refactors that affect many files at once.

Merge conflicts are a natural part of teamwork, but with conscious organization and proper tool usage, they can be minimized and quickly resolved.
