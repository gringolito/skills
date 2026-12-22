# skills

[![skills.sh](https://skills.sh/b/gringolito/skills)](https://skills.sh/gringolito/skills)

AI skills for common tasks — a collection of reusable skills for AI agents that provide procedural knowledge to help them accomplish specific tasks more effectively.

## Installation

Install all skills from this repository using the [skills.sh](https://skills.sh) CLI:

```sh
npx skills add gringolito/skills
```

This will install all skills and make them available to your AI agent.

## Skills

| Skill | Description |
| --- | --- |
| [address-pr-reviews](./skills/address-pr-reviews/) | Address review comments on pull requests |
| [ai-attribution](./skills/ai-attribution/) | Mark issues, pull requests, comments, reviews, and commits written on the user's behalf with a footnote naming the AI model that wrote them |
| [capture-ui-evidence](./skills/capture-ui-evidence/) | Show reviewers UI changes with screenshots or recordings attached to the pull request or review reply |
| [code-review](./skills/code-review/) | Review a change against the project's standards and spec, check that its tests would catch regressions, and return the findings |
| [craft-pr](./skills/craft-pr/) | Craft the current work into a clean, reviewable pull request without changing its behavior |
| [implement](./skills/implement/) | Take an agreed change or chosen prototype through TDD, review, and PR follow-up without a GitHub issue |
| [implement-issue](./skills/implement-issue/) | Take a single issue through implementation, PR, CI, and code review until the PR is merged |
| [implement-spec](./skills/implement-spec/) | Implement every sub-issue of a specification by running `implement-issue` on each in dependency order |
| [review-pr](./skills/review-pr/) | Review a pull request with `code-review` and post the findings on it as a review |
| [scope-completeness-review](./skills/scope-completeness-review/) | Check that a parent or spec issue's scope is fully built in the code, and close the issue once it is |
| [ui-feedback-loop](./skills/ui-feedback-loop/) | Iterate on UI changes with the user in a local feedback loop, and publish to the pull request only once they approve the result |
| [windbag](./skills/windbag/) | Cut verbose comments, docs, pull request and issue bodies, and commit messages during review so readers read them to the end |
| [writing-skills](./skills/writing-skills/) | Write or edit skills and other instructions meant for agents to follow |

## Agent profiles

Some skills delegate work to subagents with named agent profiles. Configure these profiles before
using the skills that depend on them:

| Profile | Purpose | Used by |
| --- | --- | --- |
| `Redactor` | Edit, compile, or prepare written text for publication | [windbag](./skills/windbag/) |
| `Reviewer` | Conduct code review sessions | [code-review](./skills/code-review/), and indirectly [implement](./skills/implement/), [implement-issue](./skills/implement-issue/) and [review-pr](./skills/review-pr/) |

## Review workflow

`code-review` returns actionable findings without publishing them. Each axis summary stays under
200 words; finding details retain the evidence needed to act on them. `review-pr` publishes those
findings as a comment-only pull request review.

Use `implement` for a request like “Implement the compact version we just tried.” The chosen
version sets the expected appearance and behavior. For a GitHub issue, `implement-issue` selects
and claims the issue, then calls `implement` with its requirements and closing link.

Both paths use TDD and review the full change before opening a pull request. The agent fixes
valid findings, explains declined or unresolved ones in the PR, and watches CI and review
comments until merge. Merging requires your explicit consent.

Use `ui-feedback-loop` while you are still deciding how the UI should look, including partway
through `implement`. It keeps quick experiments local and holds off tests, pull request updates,
and the CI runs they trigger until you approve a version. `implement` treats each change you
request as production-ready work: it runs the checks and updates the pull request every time.

## License

[MIT](./LICENSE)
