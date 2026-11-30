# Construction Change Order Cost Calculator - Setup Spec

## Purpose

Help a contractor explain to an owner how a proposed construction change affects the project budget and planned finish date. Show where the extra dollars come from and how much of the requested delay affects the finish date after accounting for available float—the schedule time available to absorb a delay.

The app is a web app: use plain HTML, CSS, and JavaScript in the root `index.html`. It must open directly in a browser and be publishable through GitHub Pages without a build step.

## Design Review

| Reviewer and date | Suggestion | Team decision | Reason |
|---|---|---|---|
| User 1 (Jakob), 2026-11-30 | Name the owner as the audience and explain available float in plain language. | Revise Purpose to say the contractor explains impacts to the owner and define available float as schedule time available to absorb a delay. | Pending; the team has not provided a reason. |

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
