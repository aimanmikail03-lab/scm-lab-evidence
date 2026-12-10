# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?
The Issue says why the change is needed and what done means. The pull request holds the change and the review, and it links to the Issue with Closes #1. Together they show the reason, the change, the check and the result in one place. Anyone can see who changed what and why.

## Q2. Why did the conflict in Part 4 happen, and how can a team reduce such conflicts?
Branch A and branch B both started from the same commit and changed the same line in different ways. Git could not choose, so it stopped the merge and asked me to decide. A team can avoid this by pulling often, using short branches and working on different files. Talking about who edits what also helps.

## Q3. What would be lost if people merged straight into main without a pull request?
Nobody would check the change, so mistakes or secrets could go into main. The link between the change and its Issue would be weak, so the history is harder to follow. A pull request also gives a chance to fix or stop a bad change before it affects others.
