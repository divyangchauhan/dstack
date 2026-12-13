---
name: ui-council
description: Trigger this if the user says 'ui council' or asks for a council to review and improve UI/UX.
---

# UI council

Use the `council` skill for reviewer selection, delegation and
coordination. Follow the review process below for UI/UX work.

Run three improvement rounds unless the user specifies otherwise.
The baseline review does not count as a round.

## Baseline

Run the application and identify the screens and interactions in
scope. Capture screenshots of each relevant state, including empty,
populated, loading, disabled and error states. Cover supported themes
and screen sizes where relevant.

Exercise the actual workflows. Check navigation, keyboard access,
feedback, validation, error recovery and persistence.

Give the council the screenshots and relevant product context.
Have each reviewer independently evaluate every screen and state
using the rubric below.

## Rubric

Score each category from 0 to 10.

1. Typography
2. Hierarchy
3. Spacing & density
4. Color & contrast
5. Iconography
6. Consistency & polish
7. Clarity
8. Overall

Overall is an independent judgment, not an average.

Require a specific observation behind each score and a concrete
recommendation for each issue. Ground visual findings in what the
reviewer can actually see.

Use `N/A` when a category does not apply and `unverified` when
evidence is insufficient.

## Review

Use fresh, read-only reviewers for each round. Give every reviewer
the same evidence and rubric. Keep the round number, target score,
previous scores and other reviewers' findings out of their briefs.

Calculate the median score for each category per screen and state.
Preserve individual scores and disagreements.

## Improve

Prioritize findings that affect usability, readability and the
user's ability to complete a task. Check each finding against the
application before accepting it.

Preserve the product's design language and existing functionality
unless the user requests a redesign.

Implement the changes you agree with. Run relevant checks, exercise
the affected workflows and capture the updated UI. Have the council
review the result again using the same rubric.

Recheck other screens affected by shared component changes.

Repeat for the requested rounds. Stop early if no justified
improvements remain. Never make arbitrary changes to chase a score.

Aim for a median Overall of at least 9/10 on every screen and state,
with no functional regressions.

If the application cannot run, review available screenshots and
source code. Mark anything you cannot verify. Never count a proposed
change as an implemented improvement.

## Report

Show before-and-after screenshots, individual scores and medians
for each round. Summarize what changed, why it changed, which
workflows were tested and what remains unresolved.

Report any screen that missed the target or could not be verified.
