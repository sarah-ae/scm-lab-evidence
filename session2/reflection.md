\# Session 2 Reflection



\## Q1. How do Issues and pull requests together support change control?



An Issue records the reason for a change and describes its expected outcome and acceptance criteria. A pull request contains the proposed changes and allows them to be reviewed before merging. Linking a pull request to an Issue improves traceability because developers can identify why a change was made. This helps ensure that changes are properly documented and controlled.



\## Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The merge conflict occurred because branch-a and branch-b modified the same line in conflict-demo.md with different deployment targets. Git could not automatically decide which version should be retained. I resolved the conflict by selecting staging as the initial deployment target, followed by production after approval. Teams can reduce conflicts by communicating regularly, pulling the latest changes and keeping branches up to date.



\## Q3. What would be lost if people merged straight into main without a pull request?



Merging directly into main would remove an important opportunity to review proposed changes before integration. Developers might introduce errors, incomplete changes or changes that do not meet the requirements. It would also reduce traceability because review discussions and links to the original Issues might be missing. Pull requests help maintain software quality and accountability.

