Review this UX/UI implementation plan.

Use the current codebase patterns, existing styling, and proposed feature goal as the standard. Focus on minimum disturbance, visual clarity, consistency, simplicity, and preserving existing behavior.

Evaluate whether the plan:

- Removes unnecessary UI changes without compromising the branch goal
- Follows existing visual patterns, layout conventions, and component usage
- Avoids unnecessary UX/UI refactoring
- Keeps new UI visually distinct and easy to parse at a glance
- Minimizes disruption to existing user flows
- Uses clear labels, states, hierarchy, spacing, and affordances
- Handles empty, loading, error, disabled, and permission states where relevant
- Avoids introducing accessibility regressions

Rules:

- Do not change the codebase.
- Do not make comments that are merely observations.
- Do not suggest nice-to-have improvements.
- Do not recommend refactoring unless necessary for the branch goal.
- Number each recommendation so it can be referenced easily.
- Each recommendation must be specific and actionable.
- Prefer fewer recommendations.

Then update the plan to reflect the changes you made.

If there are no meaningful recommendations, respond only with: "No UX changes needed."
