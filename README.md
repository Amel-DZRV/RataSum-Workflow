# Workflow

One workflow for shipping many apps as a solo developer, with AI doing as much as possible. This repo is the single place for the prompts, templates and rules behind it. Copy from here into each new project.

Starting point for now: an existing, working app where a feature is added or changed. A completely new app comes later.

## Principles

- This repo is the source of truth. Edit it here first, then re-paste into projects.
- Automate where it works, stay manual where it doesn't.
- Human gates: the brainstorm, the design review, and the final manual verification.
- Every design correction becomes a rule, so the review shrinks over time.

## The specification document

One document per feature, named `{Feature-Name}-Specification.md`, with hyphens between words. Example: `Training-Auto-Progression-Engine-Specification.md`. The feature name is also the title of the document. The template is `SpecificationTemplate.md`.

It grows through the phases:

- Each phase writes only its own sections and treats earlier ones as read-only.
- If a later phase disagrees with an earlier one, it flags the conflict instead of editing. Feature decisions go back to phase 1.
- An empty section says "n/a" and is not deleted, so a skipped section looks different from a forgotten one.
- Claude Design returns the full specification with the earlier sections copied in unchanged, and its own sections added.

Where it lives: the specification is committed to the repo of the app it belongs to, in `docs/features/<Feature-Name>/`. Together the specifications are the feature list of the app, and the duplicate check in phases 1 and 2 reads them.

Design mockups are exported as image files into a `design-mockups/` folder next to the specification. The specification links to them and describes each screen in a few lines of text, so it reads fine without opening the images.

## Setting up a new app

Once per app:

- Create a Claude project for the app. Paste `Phase1-BrainstormingPrompt.md` into its instructions, so voice mode follows it.
- Add the app's design system to Claude Design. `Phase3-DesignCreationPrompt.md` tells it to use that system, in light theme only.
- Install the Scruffy plugin and have the app's repo checked out locally.
- Scruffy keeps an own app's project docs in its repo, in `docs/` (`product.md`, `data-model.md`, `standards.md`, `decisions.md`). It creates the empty files on the first feature, and the Docs-Keeper updates them in the feature's PR.

Then every feature follows the phases below.

## Phases

Each phase's prompt is a file named `Phase{N}-{Name}Prompt.md`.

### Phase 1: Brainstorming

- Use Claude Voice with the prompt from `Phase1-BrainstormingPrompt.md` to brainstorm a new or update the existing feature.
- Name the feature and generate the specification document, filling the brainstorm sections.
- Move to phase 2 by sending the specification to Claude Code.

### Phase 2: Codebase check

- Use Claude Code with the prompt from `Phase2-CodebaseCheckPrompt.md` to read the repo and check that the feature doesn't exist yet and that no existing feature already contains these functionalities.
- Add one line to the specification recording the result: either that it was verified that nothing like this exists, or what already exists. This shows the step was done.
- If nothing like it exists, move to phase 3 with the same specification, by sending it to Claude Design.
- If the feature exists fully or partially, go back to phase 1 to rework the idea. It is no longer a new idea, it is an update to an existing feature.

### Phase 3: Design creation

- Use Claude Design, which has its own design system for each app, with the prompt from `Phase3-DesignCreationPrompt.md`. Light theme only.
- Add the design sections to the specification: design mockups, screen interactions and screen functionality.
- Export the design mockups as image files into the `design-mockups/` folder next to the specification and link them from the design mockups section.
- Move to phase 4 by sending the specification to Claude Code.

### Phase 4: Development

- Start Scruffy in the app's repo, with the specification as input:
  `/scruffy:take --spec docs/features/<Feature-Name>/<Feature-Name>-Specification.md --project <app path>`
- Scruffy's product/business and design/architecture councils review the specification. They do not redo it.
- Answer what Scruffy asks:
  - Questions about ambiguity in the specification.
  - Council disagreements.
  - The go gate on the plan. Nothing is built before you say go.
- Decide small council findings in the council and continue. If a finding changes the feature's purpose or capabilities, go back to phase 1 and redo the design.
- Scruffy builds, verifies and opens a PR. It fills `### Built` and `### Deferred` in the specification and edits nothing else in it.
- Leave the PR open. Move to phase 5 by building the feature branch on a real device.

### Phase 5: Manual verification

- Create the app on a real device.
- Test thoroughly.

Phases 1 to 3 have their prompts so far. The other phases get detailed one by one.

## To add later

- **Council before design:** if councils keep sending the flow back to redo designs, move the product/business council ahead of phase 3.
- **Feedback loop:** crashes, usage and design corrections feed the next feature and the design rules.
- **Analytics:** event tracking, added in the first update after release.
- **Accessibility:** dynamic type, VoiceOver labels, contrast. Not sure it's needed for the MVP.
- **Release and publishing:** merge, TestFlight, App Store. Parked while the app is in development.

## Files

- `Phase1-BrainstormingPrompt.md`: paste into a project's instructions for the voice brainstorm.
- `Phase2-CodebaseCheckPrompt.md`: give to Claude Code, with the path to the specification filled in.
- `Phase3-DesignCreationPrompt.md`: give to Claude Design together with the specification.
- `SpecificationTemplate.md`: the headings of the specification document, grouped by the phase that fills them.
