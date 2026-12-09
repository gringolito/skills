---
name: ui-feedback-loop
description: >-
  Iterate on UI and UX changes with the user in a fast local loop, holding back commits, pushes,
  and pull request updates until the user says the result is ready to ship. Use when the user
  wants to experiment with a frontend, says they want to iterate, tweak, or play with the UI, or
  starts giving rapid visual feedback on what they see in the running app.
---

Let the user shape a UI by looking at it and reacting, keeping the time between feedback and
visible results as short as possible. The loop ends when the user says the result is ready to
ship or abandons it. Shipping publishes only the approved version; abandoning restores the
state before the loop started.

Before making changes, establish the initial state of the working tree so experiments can be
discarded without losing unrelated work.

While the loop runs, keep every experiment local. Don't push, update pull requests, reply to
review threads, or publish anything else, even when another skill or instruction would normally
do so. Intermediate versions are experiments, not work ready for review.

Make sure the user can see the app before the first change. Run a dev server against the working
tree, with hot reload where supported, and give the user the address of the page under discussion.
Set up any data, authentication, or application state needed to evaluate the change.

Apply feedback as it arrives and keep the turnaround short. Verify that the affected page still
renders and behaves as intended. Defer tests, linters, formatters, and code review until shipping
unless they are needed to resolve a problem during the loop. Reply briefly with what changed and
where to look.

When feedback is ambiguous, offer concrete alternatives or build the most likely interpretation
and say which you chose. Avoid changing unrelated parts of the UI.

Keep every version the user has seen recoverable, so they can return to an earlier version or
compare alternatives. Give each version a short, descriptive name. Local checkpoints are
allowed, but intermediate versions must not become part of the published commit history.

When the user signals the result is ready, such as "ship it" or "looks good, update the PR",
treat that as approval to publish the agreed UI.

Discard rejected experiments and turn the approved version into production-quality code. Remove
debug styles, temporary data, dead variants, and other experimental leftovers without changing
the approved appearance or behavior. Run the tests, linters, formatters, and `code-review` skill
before publishing.

Commit the approved work as meaningful changes rather than one commit per iteration. Use
`craft-pr` to open or update the pull request and `capture-ui-evidence` to show the final UI.
If the loop was addressing review feedback, use `address-pr-reviews` to reply to the relevant
threads.

If preparing the work for shipping requires changing what the user approved, show them the
change and get their agreement before publishing.

When the user abandons the loop, restore the working tree to its initial state without
discarding unrelated work. Ask before discarding anything whose ownership or intent is unclear.
