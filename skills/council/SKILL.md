---
name: council
description: Run independent reviews or gather feedback when the user asks for a council. Use the five default models or the members they name.
---

# Council

## Choose the reviewers

Use the members named in the request, then project preferences in `AGENTS.md`
or `CLAUDE.md` if the request leaves the choice open. Otherwise use all five.
For example, "council with Sol and Neon" runs exactly two reviews. Accept
short names or exact model IDs. Keep each member on the listed provider.

| Member | Provider | Model ID | High effort option |
| --- | --- | --- | --- |
| Astra | codex | gpt-6.3-astra | reasoningEffort |
| Sol | codex | gpt-6.1-sol | reasoningEffort |
| Neon | antigravity | gemini-4-neon | thought_level |
| Opus | antigravity | claude-opus-5-5 | thought_level |
| Sonnet | antigravity | claude-sonnet-5-5 | thought_level |

In T3 Code, check `orchestrator_capabilities` for every selected provider and
model before starting any reviews. If the catalog omits models, search for
any missing ID with the tool's `search` option. Check that each provider can
run the task.
Use the provider's exact `providerInstanceId` and model ID in `delegate_task`.
Set the listed key to `high` in `target.options` when supported, unless the
user specifies another effort. For example, the target for Opus is

```json
{"providerInstanceId":"antigravity","model":"claude-opus-5-5","options":{"thought_level":"high"}}
```

Elsewhere, use the host's subagent tools if they support the same routes.
If a member is ambiguous or unavailable, identify the affected member and
ask how to proceed. Never silently replace a model, switch providers, or
shrink the council.

## Run a round

For implementation work, address outstanding PR comments, fix known issues,
and run relevant checks before the audit. Skip fixes to code the user wants
to discard. For review-only requests, leave the checkout unchanged.

Start one fresh delegate per selected model in parallel for each round.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps.

Do not wait idle. When a result arrives, check its findings against the code
at once and decide what to fix while the other delegates run. Do not edit
files while a delegate still reviews the same checkout. If the user's
instructions mark a delegate as non-blocking, do not wait for it; treat a
late result as feedback and do not record its score.

For a code review, ask each delegate for a score out of 10.
Tell code-review delegates not to deduct points for missing permanent tests on
narrow fixes, UI polish, or exotic edges when the author provides verification
proof, and to flag low-value or redundant new tests in the diff.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

For review-only work or brainstorming, report the findings and stop.
For implementation work, make the changes you agree with and request a
fresh review. Respect the user's round limit. Otherwise stop when all
blocking reviewers are satisfied or no actionable issue remains. Explain
any unresolved objections. Never add tests or extract helpers solely to
chase a higher score.

## Report the results

For code reviews, show the actual members and rounds. If the task includes
writing or updating a PR, put the results in its description before any
closing model and harness line. Otherwise use the final reply.

Here's how to report two rounds with Sol and Neon.

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Sol via Codex | 8/10 | 10/10 |
| Neon via Antigravity | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Report failed reviews
separately. Never invent a score or post the table as a PR comment.
