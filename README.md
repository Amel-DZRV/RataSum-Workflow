# Workflow

One workflow for shipping many apps as a solo developer, with AI doing as much as possible. This repo is the single place for the prompts, templates and rules behind it. Copy from here into each new project.

Starting point for now: an existing, working app where a feature is added or changed. A completely new app comes later.

## Principles

- This repo is the source of truth. Edit it here first, then re-paste into projects.
- Automate where it works, stay manual where it doesn't.
- Human gates: the brainstorm, the design review, and the final manual verification.
- Every design correction becomes a rule, so the review shrinks over time.

## Phases

### Phase 1: Brainstorming

Voice brainstorm in the project, point by point. Output: the feature doc.

Gate: you approve the feature doc.

### Phase 2: Design creation

Claude Design turns the feature doc into screens, using the design system. Once the screens are right, it writes the handoff doc: feature doc, screens, how screens connect, and functionality.

Gate: you review the screens.

### Phase 3: Engineering

The whole engineering part, run in Scruffy, with the goal of finishing without you:

- The review council (engineering, design, product, business) reviews what to build and how, and works out solutions to any problems.
- The implementation plan is written and split into parallel workstreams.
- Team agents build their workstreams.
- Verify: screenshots compared against the designs, plus QA.
- Final report: decisions made, deviations, and a screenshot list.

Today you still agree or disagree on the council's fixes. The goal is that the decisions only show up in the report.

### Phase 4: Manual verification

You go through the report and the screenshot list and check that everything looks right.

Gate: you sign off.

Only phase 1 is fully defined so far. The others get detailed one by one.

## To add later

- **Codebase check:** scan the existing app for conflicts with current code or other features before design.
- **Feedback loop:** crashes, usage and design corrections feed the next feature and the design rules.
- **Analytics:** event tracking, added in the first update after release.
- **Accessibility:** dynamic type, VoiceOver labels, contrast. Not sure it's needed for the MVP.
- **Release and publishing:** merge, TestFlight, App Store. Parked while the app is in development.

## Files

- `BrainstormSetupPrompt.md`: paste into a project's instructions for the voice brainstorm (phase 1).
