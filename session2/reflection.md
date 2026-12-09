# Reflection

## Q1. How do Issues and pull requests together support change control?

The Issue records why a change is needed and what "done" means through its acceptance criteria. The pull request carries the actual change and the review discussion, and it points back to the Issue with a closing keyword. Together they form a chain from reason to change to check to record, so anyone can later see who changed what and why.

## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

Branch A and branch B both started from the same commit and changed the same line of the same file in different ways. Git cannot decide which text is correct, so it paused the merge and asked me to choose. A team can reduce conflicts by pulling often, keeping branches short-lived, working on different files or areas, and communicating who is editing what.

## Q3. What would be lost if people merged straight into main without a pull request?

There would be no independent review, so mistakes, secrets or unrelated files could reach main unnoticed. The link between the change and its Issue would also be weaker, which makes the history harder to trace. A pull request also gives a place to discuss and a safe point to fix or stop a change before it affects everyone.
