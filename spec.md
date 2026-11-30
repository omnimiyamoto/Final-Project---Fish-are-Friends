# Construction Change Order Cost Calculator - Setup Spec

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

## Historical calculator concept

The following concept was discussed before the setup-stage scope was written. It is background for the later mockup, not implementation authorization; the setup-stage scope above remains active.

### Problem

Owners often do not understand how expensive proposed changes become.

### Users

- Contractors and owners.
- Construction and cost-estimating knowledge varies. The app should clearly explain costs and schedule impact; specific knowledge assumptions remain undecided.

### Inputs

- Material costs in US dollars (USD).
- Labor costs in USD.
- Delay duration with a clearly labeled unit; the duration unit is undecided.

### Outputs

- Direct cost increase in USD.
- Schedule impact displayed using the selected and labeled duration unit.

### Screens

- A single-page calculator explains its purpose and shows labeled fields for material costs, labor costs, and delay duration.
- The user enters the inputs and selects Calculate.
- The app displays the direct cost increase and schedule impact. Exact calculation and invalid-input behavior remain undecided.

### Platform and open decisions

- The selected platform is a web app published with GitHub Pages, kept in a single root `index.html` file.
- Decide whether direct cost is material plus labor only or includes other charges.
- Choose the delay-duration unit.
- Define handling for empty, invalid, and negative input values.
