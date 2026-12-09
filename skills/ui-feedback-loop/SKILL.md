---
name: ui-feedback-loop
description: >-
  Iterate on UI and UX changes with the user in a fast local loop, holding back commits, pushes,
  and pull request updates until the user says the result is ready to ship. Use when the user
  wants to experiment with a frontend, says they want to iterate, tweak, or play with the UI, or
  starts giving rapid visual feedback on what they see in the running app.
---

Let the user shape a UI by looking at it and reacting, with each round of feedback showing up in
the running app within moments. The loop ends when the user says the result is ready to ship, or
abandons it. Shipping leaves the branch and its pull request holding only the version the user
approved; abandoning leaves them as they were before the loop started.

While the loop runs, every change stays local. Don't commit to shared branches, push, update the
pull request, reply to review threads, or post anything else, even when another skill or
instruction you're following would normally do so after each change. Intermediate versions are
experiments, and publishing them creates noise reviewers would have to wade through.

Before the first change, make sure the user can see the app: a dev server running against the
working tree, with hot reload where the project supports it, and the address of the page under
discussion. If the page needs particular data, a signed-in user, or a specific state to show the
change, set that up too, so the user's attention stays on the design.

Apply each piece of feedback as soon as it arrives and keep the turnaround short. Check only that
the app still builds and the page still renders; leave tests, linting, and code review for
shipping unless a failure is what the user is looking at. Reply briefly with what changed and where
to look. When the feedback is ambiguous, offer two or three concrete readings, or build the most
likely one and say which you chose. Ask before changing parts of the UI the user didn't mention.

Keep every version the user has seen recoverable, so they can ask to go back to an earlier one or
compare two. Label versions in a way the user can refer to, such as a short name for what each one
tried. Keep this history local.

When the user signals the result is ready, such as "ship it" or "looks good, update the PR", treat
that as approval to publish. Drop experiments the user rejected, then turn the approved version
into production-quality code: remove leftovers like debug styles, hard-coded test data, and dead
variants, and make it meet the project's conventions and checks. Commit it as the meaningful
changes it contains rather than one commit per iteration, push, and refresh the pull request with
the `craft-pr` skill, showing the final UI with the `capture-ui-evidence` skill. If the loop was
answering review comments, reply to those threads now with the `address-pr-reviews` skill.

If shipping turns up a problem that would change what the user approved, such as a check that
forces a different layout, show the user the change and get their agreement before publishing.

When the user abandons the loop, restore the working tree to its state before the loop started,
and confirm with the user first if that would discard anything they might want to keep.
