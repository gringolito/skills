---
name: implement-issue
description: >-
  Implement a single issue end-to-end, from code changes through pull request, CI, and code
  review, until the pull request is merged. Use when the user wants one ready-for-agent issue
  picked and implemented, or says things like "dispatch the next one", "implement a ready
  issue", or "work the queue". To implement every sub-issue of a specification, use
  `implement-spec`. For a change without an issue, use `implement`.
argument-hint: "Optional: the issue number to implement, or leave this blank to auto-pick."
---

Select and claim one issue, then follow its implementation through merge.

When no issue number is provided, select the highest-ranked issue that is open, labeled
`ready-for-agent`, unassigned, and has no open `blocked_by` dependency. If an issue number is
provided and the issue has sub-issues, select the topmost of those sub-issues that meets the
same criteria. Otherwise, use the provided issue, and stop and report why if it is closed,
assigned, or blocked. If no eligible issue can be found, stop and report that.

Self-assign the issue before starting, so no one else picks it up.

Read all issue comments and any parent discussion needed to understand the requirements.
Run `implement` with the selected issue, its acceptance criteria, and that context as the spec.
Pass `Closes: #<N>` as the pull request trailer, using the selected issue's number.

Work without pausing for user sign-off. When the issue and its context leave a decision open, stop
and report it to the caller as a blocker instead of asking. Report any other blocker the same way.
