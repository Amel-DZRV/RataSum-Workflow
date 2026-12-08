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

- Use Claude Voice to brainstorm a new or update the existing feature.
- Generate a feature overview document.
- Move to phase 2 by sending the feature overview document to Claude Code.

### Phase 2: Codebase check

- Use Claude Code to read the repo and check that the feature doesn't exist yet and that no existing feature already contains these functionalities.
- Add one line to the feature overview document recording the result: either that it was verified that nothing like this exists, or what already exists. This shows the step was done.
- If nothing like it exists, move to phase 3 with the same feature overview document, by sending it to Claude Design.
- If the feature exists fully or partially, go back to phase 1 to rework the idea. It is no longer a new idea, it is an update to an existing feature.

### Phase 3: Design creation

- Use Claude Design with the prompt from `<file name to be added>`.
- Generate a handoff document that contains design mockups, their interaction and capabilities.
- Move to phase 4 by sending the `feature-design-handoff.md` document to Claude Code.

### Phase 4: Development

- Use Claude Code with the "scruffy" plugin to analyze `feature-design-handoff.md`, review it with the engineering council, generate an implementation plan, and split it into smaller tasks that can be parallelized with their own teams.
- Move to phase 5 by building the app on a real device.

### Phase 5: Manual verification

- Create the app on a real device.
- Test thoroughly.

Only phase 1 has its prompt so far. The other phases get detailed one by one.

## To add later

- **Feedback loop:** crashes, usage and design corrections feed the next feature and the design rules.
- **Analytics:** event tracking, added in the first update after release.
- **Accessibility:** dynamic type, VoiceOver labels, contrast. Not sure it's needed for the MVP.
- **Release and publishing:** merge, TestFlight, App Store. Parked while the app is in development.

## Files

- `BrainstormSetupPrompt.md`: paste into a project's instructions for the voice brainstorm (phase 1).
