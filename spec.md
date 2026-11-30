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
| User 2, 2026-11-30 | Inputs: Define each input's control, required status, unit, default, precision, and allowed limits. Decide whether available float is entered by the user or sourced from project schedule data. | Pending team decision. | The historical inputs list costs and delay only; it does not define controls, defaults, limits, or the available-float source. |
| User 2, 2026-11-30 | Calculations: Approve the cost and schedule equations, rounding rules, date/calendar handling if finish dates are calculated, and behavior for empty, nonnumeric, non-finite, or negative values. | Pending team decision. | The spec leaves the equations and invalid-input behavior undecided, and it does not define any date-based calculation. |
| User 2, 2026-11-30 | Outputs: Decide whether charts or a timeline are needed. If included, define their scales, units, baseline, timeline markers, exact labels, and empty/no-result states. | Pending team decision. | Current outputs name cost and schedule impact only; chart scales, timeline markers, labels, and empty states are unspecified. |
| User 2, 2026-11-30 | Screens and Look and Feel: Specify exact field/result labels, error and empty states, and the phone layout; keep all input and result units visible and ensure the layout remains usable at narrow widths. | Pending team decision. | The historical screen description only names a single page and Calculate action; it gives no responsive, label, or state behavior. |
| User 2, 2026-11-30 | Validation Plan: Cite trusted sources for assumptions, provide independently calculated expected answers, and add boundary/invalid-input cases plus property checks for the approved formulas. | Pending team decision. | Current validation cases cover setup only; no calculation source, independent answer set, or app-behavior properties are defined. |
| User 2, 2026-11-30 | Out of Scope: Identify first-release exclusions, considering charts/timelines, full critical-path analysis, accounts, saved estimates, integrations, automatic approval, and contract generation. | Pending team decision. | No Out of Scope section exists, so none of these features has been included or excluded by team decision. |
| User 2, 2026-11-30 | Build stages: Assign an owner and browser acceptance check to each of the four proposed stages, and document edit regions in index.html. | Pending team approval. | The spec records mockup-first sequencing and feature ownership, but does not define four build stages, browser checks, or file regions. |
| User 2, 2026-11-30 | Integration contract: Agree on input keys and formats, function names, result and error shapes, and how cost/schedule functions are exercised before integration. | Pending team decision. | No shared JavaScript interface or pre-integration test method is documented. |
| User 2, 2026-11-30 | Validation V1-V3: For every case, record inputs, synthetic source, independent arithmetic/calendar answer, and verification method. | Pending team decision. | No V1-V3 cases or calculation validation fixtures are present in the repository. |
| User 2, 2026-11-30 | Design Review audit: Compare numbered team logs with this table and record each real suggestion, decision, and reason without inferring consensus. | Pending team check. | User 1's Purpose decision is reflected in the table, its reason is still pending, User 2 decisions remain pending, and no User 3 design suggestion is recorded in the reviewed log. |

## Build Stages and Integration Plan

### Existing approved constraints

- Keep the app in the root `index.html`, using plain HTML, CSS, and JavaScript; it should open directly and publish through GitHub Pages without a build step.
- Merge the mockup before app implementation.
- User 3 owns page structure and integration; User 1 owns cost calculations and rendering; User 2 owns schedule calculations and rendering.
- The four-stage breakdown, edit regions, and acceptance checks below are proposals based on those constraints. They are **pending team approval**, not an agreed plan.

### Proposed four stages

| Stage | Owner | Browser acceptance check | Status |
|---|---|---|---|
| Mockup and page shell | User 3 | Open the root page directly in a browser. Confirm the approved mockup renders, labels and initial/empty states are visible, the narrow-phone layout is usable, and there are no runtime errors. Exact elements and visual criteria await mockup approval. | Proposed; pending team approval. |
| Cost calculation | User 1 | Exercise the cost function with the approved synthetic V1 fixture before connecting it to the UI; then confirm the browser-rendered amount and validation state match the independent expected answer and agreed cent format. V1 values and contract are pending. | Proposed; pending team approval. |
| Schedule calculation | User 2 | Exercise the schedule function with the approved synthetic V2 fixture before connecting it to the UI; then confirm the rendered delay/date result and validation state match the independently calculated result. Units, date behavior, and V2 values are pending. | Proposed; pending team approval. |
| Integration and release check | User 3, with User 1 and User 2 verifying their features | Open the integrated page directly and, when published, through GitHub Pages. Run V1-V3 in the browser at desktop and narrow-phone widths; confirm labels, outputs, errors, and empty states, and check for runtime errors. Exact cases and release criteria are pending. | Proposed; pending team approval. |

### Proposed index.html edit regions

The following boundaries are suggested to reduce conflicts in the shared file; teammates must confirm them before editing:

- **User 3:** document shell, shared styles, page structure, accessibility, and integration/event wiring.
- **User 1:** cost calculation function and cost-specific result rendering.
- **User 2:** schedule calculation function and schedule-specific result rendering.
- **Shared boundary:** User 3 owns final integration; User 1 and User 2 coordinate changes to shared markup, styles, or event wiring with User 3 first.

### Proposed JavaScript contract

All entries in this table are **pending team agreement**. Candidate names and formats are suggestions, not implementation decisions.

| Item | Candidate for team discussion | Status |
|---|---|---|
| Input keys | `materialCostCents`, `laborCostCents`, `requestedDelayDays`, `availableFloatDays`, and `plannedFinishDate` only if a baseline date is approved. | Pending. |
| Money and date formats | Store money as integer cents and display USD with two decimal places. If dates are needed, accept an ISO `YYYY-MM-DD` date and agree on the display format and calendar-day rules. | Pending. |
| Function names | `calculateCost(inputs)` and `calculateScheduleImpact(inputs)`. Keep calculation functions independent of DOM rendering so they can be exercised before integration. | Pending. |
| Result and error shapes | Return a structured success result or a structured error with a stable code and user-facing message; agree on exact keys and whether multiple field errors are supported. | Pending. |
| Error and empty states | Agree how blank, malformed, non-finite, negative, and out-of-range values behave; define the initial empty state and ensure stale results are not presented as current. | Pending. |
| Pre-integration exercise | Call each calculation function independently in a browser with synthetic fixtures; compare its result to a separately prepared hand calculation/calendar count before connecting it to the page. Agree on exact invocation and evidence to retain in `02_validation/`. | Pending. |

### Validation case register

No app validation cases are approved yet. V1-V3 below are proposed categories only; each case needs concrete inputs, a synthetic source, an independently derived expected answer, and a repeatable verification method before it can be used as acceptance evidence.

| Case | Proposed coverage | Inputs | Synthetic source | Independent expected arithmetic or calendar count | Verification method |
|---|---|---|---|---|---|
| V1 | Cost calculation, including a normal and a boundary/zero case. | Pending cost fields, valid ranges, and values. | Pending; create and label a synthetic fixture in `02_validation/`. | Pending approved cost formula and independent hand calculation in cents. | Pending; proposed browser invocation of the pure function followed by UI comparison. |
| V2 | Schedule calculation with delay relative to available float; include date/count behavior only if approved. | Pending delay, float, units, and any baseline date. | Pending; create and label synthetic schedule data in `02_validation/`. | Pending approved schedule rule and independent calendar count or net-duration calculation. | Pending; proposed independent hand count, browser function invocation, and UI comparison. |
| V3 | Integrated boundary, invalid-input, and empty/result states across the approved features. | Pending approved boundary and invalid values. | Pending; use synthetic values only. | Pending independently derived expected values, errors, and calendar counts if date behavior is in scope. | Pending; proposed direct-browser end-to-end check at desktop and narrow-phone widths. |

### Missing items and design submission checklist

The following checklist is not complete until the team has resolved the pending items and supplied evidence:

- [ ] Approve the four stages, owners, and browser acceptance check for each stage.
- [ ] Approve the `index.html` edit regions and shared-boundary coordination with User 3.
- [ ] Agree on input keys, controls, units, defaults, limits, and invalid-input behavior.
- [ ] Agree on integer-cent handling, USD display/rounding, date format, and calendar rules.
- [ ] Agree on calculation function names, input/output shapes, and structured error states.
- [ ] Agree on how each function is independently exercised before UI integration.
- [ ] Complete V1-V3 with concrete inputs, labeled synthetic sources, independent expected arithmetic/calendar counts, edge/property checks, and repeatable verification methods.
- [ ] Approve exact output labels, chart/timeline requirements or exclusions, empty states, and phone layout.
- [ ] Record first-release Out of Scope decisions.
- [ ] Verify every actual team suggestion and decision in Design Review, with the real reviewer, decision, and reason; keep unresolved items explicitly pending.
- [ ] Run and record the browser acceptance checks; direct-browser and GitHub Pages behavior remain unverified until tested.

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
