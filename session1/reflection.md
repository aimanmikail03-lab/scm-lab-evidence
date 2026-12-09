# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?
A commit history records every change with a message, author and date, so I can find when and why something changed. For example, if a bug appeared in the README or notes, I could use git log to see my commits "Add README for SCM evidence repository", "Add student name to README" and "Add .gitignore" and check which one introduced it. Because each commit is small and has a clear message, I can compare versions with git diff or go back to a good state. This saves time during maintenance because I do not have to guess what happened.

## Q2. Explain the difference between Git and GitHub
Git is the version control program that runs on my computer and stores the history in the local repository. GitHub is an online service that hosts Git repositories and adds collaboration features such as pull requests and issues. My exercise repository was created by GitHub Skills and lives on GitHub, where I used the browser to branch, commit and merge. My scm-lab-evidence repository was first created locally with git init and then published to GitHub with git remote add and git push.

## Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?
Working on a branch keeps unfinished or wrong changes away from main, so main stays stable. The pull request lets someone review the change and the bot or team check it before it is merged. This reduces the risk of breaking the main version and makes it easy to see exactly what changed and why. If the change is bad, it can be fixed or discarded without affecting main.

## Q4. State which of your commands changed only your computer and which changed GitHub.
Only my computer: git init, git status, git add, git commit, git diff, git log, git switch, git branch, git merge, git restore, git remote add and git clone (which copies from GitHub but creates a local folder). GitHub was changed by git push, and by actions in the browser such as creating the repository and the pull requests in the exercise. git pull changed only my local copy, but it downloaded changes that were already on GitHub.

## Concept table

| Term | Definition in one sentence |
| --- | --- |
| Repository | The project folder together with its full history of changes. |
| Working tree (working directory) | The files I see and edit on my computer, showing the current branch. |
| Staging area (index) | The list of changes I have selected for the next commit. |
| Commit | A saved snapshot of the project with a message, author and date. |
| Branch | A movable pointer to a line of commits, used for parallel work. |
| Merge | Combining the work of two branches into one. |
| Remote | A copy of the repository on another server, for example origin on GitHub. |
| Push / Pull / Clone | Push uploads my commits; pull downloads and integrates new commits; clone copies a remote repository for the first time. |
