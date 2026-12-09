---
name: ui-feedback-loop
description: >-
  Iterate on UI and UX changes with the user in a fast loop, keeping changes local until the user
  says the result is ready to ship. Use when the user wants to experiment with a frontend, says
  they want to iterate, tweak, or play with the UI, or starts giving rapid visual feedback on what
  they see in the running app.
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

Before the first change, make sure the user can view the running app from this working tree, with
live updates where supported, and tell them where to look if it isn't already open. Set up any
data, authentication, or application state needed to evaluate the change.

Apply feedback as it arrives and keep the turnaround short. Verify that the affected view still
renders and behaves as intended. Defer tests, linters, formatters, and code review until shipping
unless they are needed to resolve a problem during the loop. Reply briefly with what changed and
where to look, identifying the version by name.

When feedback is ambiguous, offer concrete alternatives or build the most likely interpretation
and say which you chose. Ask before changing parts of the UI the user didn't mention.

Keep every version the user has seen recoverable, so they can return to an earlier version or
compare alternatives. Give each version a short, descriptive name the user can refer to. Local
checkpoints are allowed, but intermediate versions must not become part of the published commit
history.

When the user clearly signals the result is ready, such as "ship it" or "looks good, update the
PR", treat that as approval to publish the agreed UI. Do not treat ambiguous praise like "looks
good" as approval to publish; ask when unsure.

Discard rejected experiments and turn the approved version into production-quality code. Remove
debug styles, temporary data, dead variants, and other experimental leftovers without changing
the approved appearance or behavior. Run the tests, linters, formatters, and the `code-review`
skill, and address valid findings before publishing.

Commit the approved work as meaningful changes rather than one commit per iteration. Use
`craft-pr` to open or update the pull request. If the loop was addressing review feedback, use
`address-pr-reviews` to reply to the relevant threads.

If preparing the work for shipping requires changing what the user approved, show them the
change and get their agreement before publishing.

When the user abandons the loop, undo only the changes made for the experiment. Preserve
unrelated work, including changes made during the loop. Ask before discarding anything whose
ownership or intent is unclear.
