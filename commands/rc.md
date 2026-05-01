Review the current branch changes.

First, run a git diff between the current branch and the staging branch. If I provide a specific comparison branch, use that branch instead.

Then review the diff and provide a concise summary of the changes.

After the summary, provide actionable recommendations but ONLY if they are necessary to achieve the branch goal.

Focus on:

- Removing unnecessary changes without compromising the branch goal
- Following existing codebase patterns and conventions
- Avoiding unnecessary refactoring
- Identifying security concerns or vulnerabilities
- Identifying performance issues
- Following best practices
- Verifying that sufficient automated tests were added or updated

Rules:

- Do not change the codebase.
- Do not make comments that are merely observations.
- Do not suggest nice-to-have improvements.
- Do not recommend refactoring unless it is necessary for the branch goal.
- Number each recommendation so it can be referenced easily.
- Each recommendation must be specific and actionable.
- Prefer fewer recommendations.
- If there are no meaningful recommendations, respond only with: "No changes needed."
