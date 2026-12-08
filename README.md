# Workflow

One workflow for shipping many apps as a solo developer, with AI doing as much as possible. This repo is the single place for the prompts, templates and rules behind it. Copy from here into each new project.

Starting point for now: an existing, working app where a feature is added or changed. A completely new app comes later.

## Principles

- This repo is the source of truth. Edit it here first, then re-paste into projects.
- Automate where it works, stay manual where it doesn't.
- Human gates: the brainstorm, the design review, and the final report.
- Every design correction becomes a rule, so the review shrinks over time.

## Phases

| # | Phase | What happens | Gate |
|---|-------|--------------|------|
| 1 | Ideation | Voice brainstorm in the project, point by point. Output: the feature doc. | You approve the feature doc |
| 2 | Design | Claude Design turns the feature doc into screens, using the design system. | You review the screens |
| 3 | Handoff | Claude Design writes the handoff doc: feature doc, screens, how screens connect, functionality. | None |
| 4 | Review council | Scruffy: engineering, design, product and business critique the handoff and propose fixes. | You agree or disagree (later: only contested items) |
| 5 | Implementation plan | The reviewed handoff becomes a plan split into parallel workstreams. | None |
| 6 | Build | Team agents build their own workstreams. | None |
| 7 | Verify | Screenshots compared against the designs, plus QA. | None |
| 8 | Report | Decisions made, deviations, and a screenshot list for a quick check. | You review the report |

Only phase 1 is fully defined so far. The others get detailed one by one.

## To add later

- **Codebase check:** scan the existing app for conflicts with current code or other features before design.
- **Feedback loop:** crashes, usage and design corrections feed the next feature and the design rules.
- **Analytics:** event tracking, added in the first update after release.
- **Accessibility:** dynamic type, VoiceOver labels, contrast. Not sure it's needed for the MVP.
- **Release and publishing:** merge, TestFlight, App Store. Parked while the app is in development.

## Files

- `BrainstormSetupPrompt.md`: paste into a project's instructions for the voice brainstorm (phase 1).
