# Construction Change Order Cost Calculator — Setup Spec

## Setup-stage scope

This stage establishes the team workflow and repository structure only. Do not implement calculator or schedule behavior yet. The initial app mockup is the first app implementation and begins in Step 4.

The eventual app must use plain HTML, CSS, and JavaScript in the root `index.html`, work when opened directly in a browser, and be publishable through GitHub Pages without a build step.

## Ownership and placement

- User 3 owns page structure and integration in `index.html`.
- User 1 owns cost functions and rendering.
- User 2 owns schedule functions and rendering.
- `00_planning/` holds design notes and team contributions.
- `01_data/` holds only source inputs or fixtures actually used.
- `02_validation/` holds hand calculations and test results.
- `03_output/` holds screenshots and demo evidence.
- `prompt-log/` holds one append-only prompt log for each user.
- Root `prompts.md` links to all three logs.

Merge the mockup before app implementation. For later work, sync with `main` and coordinate before editing the same region of the shared page. Each teammate reviews their own diff and explicitly authorizes Git commands before an agent runs them.

## Setup validation cases

1. Confirm all required root files, numbered folders, numbered-folder READMEs, and three teammate logs exist.
2. Confirm `prompts.md` links to `prompt-log/agent-1.md`, `prompt-log/agent-2.md`, and `prompt-log/agent-3.md`.
3. Confirm `AGENTS.md` records identity/log mapping, append-only prompt logging, folder placement, feature ownership, mockup-first sequencing, coordination, and Git authorization.
4. Confirm root `index.html` is a valid minimal HTML document with a setup-stage placeholder and no calculator implementation.
5. Confirm the current request's prompt log contains the prompt verbatim, the changes made, checks actually run, unverified checks, and outcome.

Record which cases were run and their outcomes in the active teammate log. If a case cannot be run, mark it **Unverified** rather than implying it passed.

## Earlier project draft (retained from main)

The following draft is preserved for history. The setup scope above selects the Construction Change Order Cost Calculator, a browser-based root `index.html`, and its team workflow; those decisions supersede the undecided items in this earlier draft.

```text
# Fish Are Friends - Project Specification

## Users

- **Who will use the app?** To be decided.
- **What do they already know?** To be decided.

## Screens

- **What does the user see first?** To be decided.
- **What can the user click or do?** To be decided.
- **What happens after each action?** To be decided.

## Platform and structure

- **Platform:** To be decided between:
  - A web app with a single `index.html` file, published with GitHub Pages.
  - A desktop app in `app.py`, started with `python app.py`, using Tkinter, CustomTkinter, or PySide6.
- **Project files:** To be decided after choosing the platform.
```
