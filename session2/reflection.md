# Reflection

## Q1: How do Issues and pull requests together support change control?
Issues document what change is needed, why it matters, and the acceptance criteria before implementation begins. Pull requests tie code or documentation changes to a specific branch and issue so reviewers can inspect the diff and discuss adjustments before merging into `main`. Using closing keywords like `Closes #1` links the work item to the merged change and automatically closes the issue upon merge. Together, they create an auditable trail from request to review to integration.

## Q2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict in Part 4 happened because `branch-a` and `branch-b` modified the same lines or overlapping sections of the same file independently before merging. When Git merged them, it could not automatically decide which version to keep and inserted conflict markers for manual resolution. A team can reduce conflicts by keeping branches short-lived, pulling `main` frequently, and dividing work across separate files or clearly scoped sections. Clear communication about overlapping edits before starting work also prevents collisions.

## Q3: What would be lost if people merged straight into `main` without a pull request?
Merging directly into `main` without a pull request removes peer or structured review before changes land on the shared baseline. Broken formatting, incomplete acceptance criteria, or unintended edits could slip into `main` and disrupt others' work. It also weakens traceability because changes lack a clear discussion record, review context, and explicit link back to the motivating issue. Over time, history becomes harder to audit and understand when troubleshooting issues.