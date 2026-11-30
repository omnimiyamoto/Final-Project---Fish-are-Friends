# Construction Change Order Cost Calculator - Setup Spec

## Purpose

Help a contractor explain to an owner how a proposed construction change affects the project budget and planned finish date. Show where the extra dollars come from and how much of the requested delay affects the finish date after accounting for available float—the schedule time available to absorb a delay.

The app is a web app: use plain HTML, CSS, and JavaScript in the root `index.html`. It must open directly in a browser and be publishable through GitHub Pages without a build step.

## Design Review

| Reviewer and date | Suggestion | Team decision | Reason |
|---|---|---|---|
| User 1 (Jakob), 2026-11-30 | Name the owner as the audience and explain available float in plain language. | Revise Purpose to say the contractor explains impacts to the owner and define available float as schedule time available to absorb a delay. | Pending; the team has not provided a reason. |
| User 2 (Omni), 2026-11-30 | Purpose and Users: Specify that the contractor prepares and explains the estimate, while the owner reviews it. Decide whether the owner approves, rejects, or requests a revision; the app should inform rather than decide. | Pending. | Purpose now names both parties, but the workflow and owner's decision are not defined. |
| User 2 (Omni), 2026-11-30 | Inputs: Define whether material and labor costs are totals or itemized amounts. Add available float and choose consistent units for delay, float, and any finish-date input. | Pending. | The Purpose depends on available float, but the historical input list omits it and leaves duration units undecided. |
| User 2 (Omni), 2026-11-30 | Calculations: Define the direct-cost formula and how available float reduces the requested delay. Decide whether the result is a duration shift or a revised finish date. | Pending. | No formulas are specified, so the main outputs cannot yet be calculated or verified. |
| User 2 (Omni), 2026-11-30 | Outputs: Distinguish the direct change-order amount, cost breakdown, net schedule impact after float, and revised finish date. Specify currency rounding and duration labels. | Pending. | The Purpose mentions budget and finish date, while the historical Outputs mention only a cost amount and schedule duration. |
| User 2 (Omni), 2026-11-30 | Screens and Look and Feel: Describe the contractor's entry form and the owner's explanation/results view, including help text, errors, and accessible, responsive presentation. | Pending. | The historical Screens section only names a single form and Calculate action; no results or error states are described. |
| User 2 (Omni), 2026-11-30 | Out of Scope: State whether accounts, saved estimates, project-system integrations, full critical-path analysis, automatic approval, and contract generation are excluded. | Pending. | No Out of Scope section exists, leaving the intended depth of the schedule and change-order workflows unclear. |
| User 2 (Omni), 2026-11-30 | Design Review: Define reviewers, timing, acceptance criteria, and how the team records decisions and reasons. | Pending. | The table captures suggestions, but the existing team decision is pending without a rationale or review criteria. |
| User 2 (Omni), 2026-11-30 | Validation Plan: Add hand-calculated cases for the agreed formulas, including delay within, equal to, and beyond available float, zero costs, and invalid or negative entries. | Pending. | Current validation cases cover setup files and the placeholder only; app behavior checks are explicitly unverified. |
| User 2 (Omni), 2026-11-30 | Platform/Structure/Team Workflow: The single-file web platform and GitHub Pages plan are clear. Reconcile the team roster and assigned roles before implementation. | Pending. | The spec assigns work to User 1, User 2, and User 3, while an earlier team note described a two-person team. |

## Setup scope

This stage establishes the team workflow and repository structure. The root `index.html` stays a minimal placeholder while the team writes and reviews the spec. App implementation begins with the mockup in Step 4.

## Ownership and placement

- User 3 owns page structure and integration in `index.html`.
- User 1 owns cost functions and rendering.
- User 2 owns schedule functions and rendering.
- `00_planning/` holds design notes and team contributions.
- `01_data/` holds source inputs or fixtures actually used.
- `02_validation/` holds hand calculations and test results.
- `03_output/` holds screenshots and demo evidence.
- `prompt-log/` holds one append-only prompt log for each user.
- `chats/` holds each team member's actual exported AI-agent conversations in their named archive file.
- Root `prompts.md` links to all three prompt logs and all three chat archives.

Merge the mockup before app implementation. For later work, sync with `main` and coordinate before editing the same region of the shared page. Each teammate reviews their own diff and explicitly authorizes Git commands before an agent runs them.

## Setup validation cases

1. Confirm all required root files, numbered folders and READMEs, three prompt logs, and the `chats/` README and member files exist.
2. Confirm `prompts.md` links to all three prompt logs and all three named chat archives.
3. Confirm `AGENTS.md` maps each User 1/2/3 identity to its matching prompt log and Team Member 1/2/3 chat archive, and explains export handling.
4. Confirm `index.html` remains a minimal setup placeholder and this spec defines a plain HTML/CSS/JavaScript web app in the root file.
5. Confirm the active prompt log contains the submitted prompt verbatim, changes, checks run, unverified checks, and outcome.
6. Confirm each chat archive is clearly marked as awaiting real exports; do not fabricate conversation transcripts.

Record which setup cases were run and their outcomes in the active teammate log. App behavior checks remain unverified until the Step 4 implementation exists.

## Historical calculator concept

The following concept was discussed before the setup-stage scope was written. It is background for the later mockup, not implementation authorization; the setup scope above remains active.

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
