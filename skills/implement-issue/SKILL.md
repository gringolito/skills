---
name: implement-issue
description: >-
  Implement a single issue end-to-end, from code changes through pull request, CI, and code
  review, until the pull request is merged. Use when the user wants one ready-for-agent issue
  picked and implemented, or says things like "dispatch the next one", "implement a ready
  issue", or "work the queue". To implement every sub-issue of a specification, use
  `implement-spec`.
argument-hint: "Optional: the issue number to implement, or leave this blank to auto-pick."
---

Take a single issue from open to a merged pull request without pausing for user sign-off.

When no issue number is provided, select the highest-ranked issue that is open, labeled
`ready-for-agent`, unassigned, and has no open `blocked_by` dependency. If an issue number is
provided and the issue has sub-issues, select the topmost of those sub-issues that meets the
same criteria. Otherwise, use the provided issue, and stop and report why if it is closed,
assigned, or blocked. If no eligible issue can be found, stop and report that.

Self-assign the issue before starting, so no one else picks it up.

Read the issue and all its comments. If it has a parent, read enough of the parent and its
comments to understand the context the issue depends on. Plan the implementation. For code changes
identify the seams under test; seams gathered from the issue and its acceptance criteria count as
confirmed.

Change only what the issue requires. All agents writing code use the `tdd` skill. Run the tests,
linters, and formatters locally before reporting the work as done. You can use sub-agents when
useful. If you do, give them the issue, the relevant parent context, your plan, and these rules.

Before opening the pull request, run the `code-review` skill against the issue and the complete
implementation, including branch commits, staged, unstaged, and untracked implementation files.
Evaluate each finding on its merits. Make the smallest changes necessary to address valid concerns,
avoid scope creep, and push back on findings that you disagree with.

Allow up to three review rounds. The first reviews the complete implementation; subsequent rounds
focus on changes made since the previous review and any outstanding findings. Extend the limit to
five rounds only when unresolved findings involve security, permissions, authentication, or data
loss. You may stop the reviews early when only nits or no actionable findings remain. After
addressing findings, run the tests, linters, and formatters locally before reviewing again. Continue
until no findings remain that warrant changes or the round limit is reached.

Then open a clear, concise, reviewable pull request with a `Closes: #<N>` trailer. Briefly explain
any declined or unresolved findings and their technical rationale in the pull request description.
Subscribe to the change request once the pull request is open to receive CI, comment, review, and
closure updates instead of polling, and see the pull request through until it is merged. After
every push, check CI and fix any failures your changes caused. If three consecutive pushes don't
turn CI green, stop and report it as a blocker. Leave pre-existing and environmental failures
alone, and never make CI pass by weakening or deleting a test.

Address every review or comment on the pull request with the `address-pr-reviews` skill. Run the
relevant tests, linters, and formatters locally before each push, and get CI green again.

Keep watching the pull request for new comments and further review rounds, and repeat the same
cycle for each one, until the pull request is merged.

Always add AI attribution to every commit, pull request, review comment, and reply, including
those written by sub-agents.

Never merge the pull request without the user's explicit consent.

Stop early and report a blocker when the issue and its context aren't enough to implement it,
when a decision is needed that they don't answer, or when a failure blocks progress and can't
be fixed safely.
