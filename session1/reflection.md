# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?
A commit history shows what changed, when and why. If a bug appears, I can check the commits one by one to find which change caused it. For example, my commits "Add README for SCM evidence repository", "Add student name to README" and "Add .gitignore" each changed one thing, so a problem is easy to find. I can also go back to an older version if needed.

## Q2. What is the difference between Git and GitHub?
Git is the tool on my computer that saves my project history. GitHub is a website that stores Git repositories online and lets people work together. My exercise repository skills-introduction-to-github was created on GitHub and I used the website for it. My scm-lab-evidence repository started on my computer with git init, then I pushed it to GitHub.

## Q3. What risk does a branch and pull request reduce?
A branch keeps my changes away from main until they are ready. A pull request lets someone check the changes before they are merged. This lowers the risk of putting a mistake into main. If the change is wrong, I can fix it or delete the branch and main stays safe.

## Q4. Which commands changed only my computer and which changed GitHub?
These changed only my computer: git init, status, add, commit, diff, log, switch, branch, merge, restore, remote add, clone and pull. Git push changed GitHub, and so did actions on the website, like creating a repository or merging a pull request. Git pull only changes my computer, but it downloads what is already on GitHub.

## Concept table
| Term | My definition |
|---|---|
| Repository | A project folder that also keeps all its past changes. |
| Working tree | The files I see and edit on my computer. |
| Staging area | A waiting area for the changes I want in my next commit. |
| Commit | A saved version of my project with a message. |
| Branch | A separate line of work that does not touch main. |
| Merge | Joining the changes of one branch into another. |
| Remote | A copy of the repository on a server, like GitHub. |
| Push / Pull / Clone | Push sends my commits to GitHub. Pull brings new commits from GitHub to my computer. Clone makes a copy of a GitHub repository on my computer. |
