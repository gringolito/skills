---
name: implement
description: >-
  Take an agreed change through implementation, review, and pull request follow-up until merge.
  Use when the user wants to implement a chosen prototype or an agreed change without an issue.
  For a GitHub issue or work from the queue, use `implement-issue`.
argument-hint: "The change or prototype variant to implement"
---

Implement only the agreed change and follow its pull request until merge. Use the user's request
and decisions as the spec. If the scope is unclear or a decision belongs to the user, ask before
proceeding. Stop and report any blocker you can't resolve safely.

For a prototype, use the chosen variant's appearance and behavior as the spec. Keep the prototype
as a reference, separate from the production implementation. Leave experimental scaffolding and
rejected variants out of the pull request. Verify the result against the chosen variant and get
agreement before departing from it.

Plan the change and identify the public interfaces to test. Interfaces established by the spec
and its acceptance criteria count as confirmed. Every agent writing code uses `tdd`. Give any
subagents the spec, relevant context, plan, and applicable rules. Use `ai-attribution` for all
published work, including work by subagents.

Run the relevant tests, linters, and formatters locally before each review round and each push.
Before opening the pull request, give `code-review` the spec and the complete implementation,
including branch commits and staged, unstaged, and untracked implementation files.

Evaluate each finding on its merits. Make the smallest changes necessary to address valid concerns,
avoid scope creep, and push back on findings that you disagree with.

Allow up to three review rounds. The first reviews the complete implementation; subsequent rounds
focus on changes made since the previous review and any outstanding findings. Extend the limit to
five rounds only when unresolved findings involve security, permissions, authentication, or data
loss. You may stop the reviews early when only nits or no actionable findings remain. Continue
until no findings remain that warrant changes or the round limit is reached.

Use `craft-pr` to open or update the pull request. Briefly explain the technical reasons for
any declined or unresolved findings. Work directly from the spec without creating or assigning
an issue. Include an issue-closing trailer only when the caller supplies it.

Subscribe to the pull request for CI, comments, reviews, and closure updates instead of polling.
Use `address-pr-reviews` for every review and comment. After each push, check CI and fix failures
your changes caused. Leave unrelated and environmental failures alone. Don't weaken or delete
tests to pass CI. If CI stays red for three consecutive pushes, stop and report the blocker.

Keep watching through merge, even when CI is green. Merge only with the user's explicit consent.
If the pull request closes without merging, stop and report it.
