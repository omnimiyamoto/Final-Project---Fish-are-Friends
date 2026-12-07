# Construction Change Order Cost Calculator - Setup Spec

## Purpose

Help a contractor explain to an owner how one or more construction change orders affect direct material and labor costs, net schedule delay, and schedule delay costs. Available float is schedule time available to absorb a delay. Delay costs apply only to each change order's net delay after float. The calculator reports each change order separately and sums costs and individual net-delay days; summed days are not represented as a combined project schedule impact. Each change order's revised finish date is calculated independently from the shared planned finish date; the calculator does not calculate one combined revised finish date. A team-approved next stage adds a print-ready owner summary with baseline/revised budget and finish comparisons.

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
| User 2, 2026-11-30 | Minimal V1: Implement the direct-cost and net-delay calculator with a shared single-page interface. | User 2 confirmed team approval to implement and integrate all sections. V1 direct cost is material plus labor; net delay is `max(0, requested delay - available float)`. Use calendar-day inputs, user-entered float, and report net duration only. | User 2 selected minimal V1 and both formulas, and confirmed team coordination. These decisions resolve the V1 calculation and schedule-output questions; broader product decisions remain open. |
| User 2, 2026-11-30 | V1 inputs, interface, and errors: Define the shared input keys, integer-cent handling, function names, result/error shapes, blank state, and invalid-data behavior. | V1 implementation uses required blank-by-default inputs; USD amounts are parsed to integer cents; delay and float are non-negative whole calendar days. Calculation functions return structured success/error values and are callable independently before UI integration. | These are implementation choices needed for the authorized V1. Inputs are labeled, errors are shown, and stale results are cleared on edits. |
| User 2, 2026-11-30 | V1 validation: Fill V1-V3 with synthetic inputs, independently calculated expected results, and browser/function verification. | V1-V3 are defined below with hand-checkable expected values and browser verification. | Fixtures are synthetic and expected values are independently calculated from the approved V1 formulas. |
| User 1 (Jakob), 2026-12-01 | Design a print-ready owner summary with the change name, baseline, revised costs and finish, material/labor visual, timeline, and float assumption. Define behavior, spec updates, and print-preview checks before coding. | Approved as proposed: require the change name, baseline budget, and planned finish date; calculate revised budget as baseline plus direct materials/labor and revised finish as planned finish plus net delay after available float; show exact cost values, material/labor visual, delay timeline, and float assumption in a print-ready owner summary. | The owner needs a clear comparison of project baseline and revised budget/finish; the approved inputs and formulas make those comparisons calculable. |
| User 1 (Jakob), 2026-12-07 | Add an input for the cost of schedule-delay days and show how it changes the cost estimate. | Apply the entered USD-per-calendar-day rate to net delay days after float, and include the resulting schedule cost in total cost increase and revised budget. | Days absorbed by available float do not push the finish and therefore do not incur the added schedule-delay cost. |
| User 1 (Jakob), 2026-12-07 | Show each change order separately, followed by a sum of the change orders; show both individual and summed net-delay days. | Start with one blank change order on app launch; allow change-order rows to be added and removed. Show each row's direct cost, net delay, schedule cost, and total increase, followed by summed costs and the sum of individual net-delay days. Do not label the day sum as a combined project delay. No persistence across reloads is added. | Per-order results preserve cost attribution; the totals provide a combined estimate without implying that schedule days from separate changes necessarily combine into one project delay. |
| User 1 (Jakob), 2026-12-07 | Choose whether revised finish dates should be combined across change orders. | Show each order's revised finish date as if that order applies alone; do not calculate a combined revised finish date. | The available inputs describe separate order impacts, not their combined project critical-path relationship. |

Earlier Pending entries record the review state before the relevant approvals. The decisions above resolve technical items only for minimal V1, multiple change orders, schedule delay costing, and the approved owner-summary extension; owner approval workflow and unrelated future features remain pending.

## Build Stages and Integration Plan

### Existing approved constraints

- Keep the app in the root `index.html`, using plain HTML, CSS, and JavaScript; it should open directly and publish through GitHub Pages without a build step.
- Merge the mockup before app implementation.
- User 3 owns page structure and integration; User 1 owns cost calculations and rendering; User 2 owns schedule calculations and rendering.
- User 2 confirmed that the team approved implementing and integrating all sections for minimal V1. The stage owners follow the existing feature assignments.

### V1 implementation stages

| Stage | Owner | Browser acceptance check | Status |
|---|---|---|---|
| Mockup and page shell | User 3 | Open the root page directly in a browser. Confirm the V1 page renders, labels and initial/empty states are visible, the narrow-phone layout is usable, and there are no runtime errors. | Approved for minimal V1; browser check run for this implementation. |
| Cost calculation | User 1 | Exercise `calculateCost` for each change order with direct costs and its per-net-delay-day rate; confirm per-order results, aggregate costs, summed net days, revised amount, and field validation against independent integer-cent answers in the browser. | Delay-cost and two-change-order aggregate form verified in browser. |
| Schedule calculation | User 2 | Exercise `calculateScheduleImpact` with V2 before connecting it to the UI; confirm the rendered net delay matches the independently calculated calendar-day result. | Net delay, float used, individual revised finish dates, and timelines verified in the browser. |
| Integration and release check | User 3, with User 1 and User 2 verifying their features | Open the integrated page directly in a browser. Run V1-V3, delay-cost, and multiple-change-order cases at desktop and narrow-phone widths; confirm labels, outputs, errors, empty states, and no horizontal overflow or runtime errors. | Browser checks verified two per-order results and revised dates, aggregate totals, validation, and calculator layout at 375px. Full-page horizontal overflow persists in the static mockup badge; GitHub Pages publication remains unverified. |

### Approved next stage: Print-ready owner summary

The team approved this extension on 2026-12-01. The schedule date calculation and per-order timeline are implemented as Stage 3; the baseline-budget comparison, named owner summary, and print-ready behavior below remain pending implementation and their acceptance checks.

#### Behavior and inputs

- Require a trimmed, non-empty change name.
- Add a required baseline project budget in USD. Parse it with the existing non-negative, up-to-two-decimal-place money rules and represent it in integer cents.
- Reuse the required project planned finish date using an ISO calendar date (`YYYY-MM-DD`). Do not interpret the date as a time or apply a timezone.
- Continue to require material cost, labor cost, requested delay, and available float from V1. Add a required cost per net delay day in USD per calendar day; parse all money inputs to integer cents. Delay and float remain non-negative whole calendar days.
- Keep direct cost equal to material plus labor. Calculate schedule cost as `netDelayDays * delayCostPerDayCents`, where `netDelayDays = max(0, requestedDelayDays - availableFloatDays)`. Calculate total cost increase as direct cost plus schedule cost, and revised budget as `baselineBudgetCents + totalCostIncreaseCents`; reject any unsafe integer result.
- Keep net delay equal to `max(0, requestedDelayDays - availableFloatDays)` and float absorbed equal to `min(requestedDelayDays, availableFloatDays)`. Calculate revised finish by adding net delay calendar days to planned finish using Gregorian date-only arithmetic. Weekends and holidays are not excluded.
- Blank or invalid required values show field-specific errors and no stale or printable estimate.

#### Owner summary and print behavior

- Show each change order's name, direct cost increase, cost per net delay day, schedule delay cost, total cost increase, requested delay, float absorbed, and net delay; then show the project baseline budget, summed costs, revised budget, planned finish, and revised finish. Keep exact USD amounts and calendar-day units beside their visuals.
- Show materials, labor, and schedule delay cost as a stacked cost visual; show baseline and revised budgets on a shared scale. Exact labels remain visible so zero and small increases are legible and values do not depend on color alone.
- Show a delay timeline that distinguishes requested delay, time absorbed by available float, and net delay, with planned and revised finish dates.
- State the float assumption plainly: available float is schedule time available to absorb a delay; the estimate assumes entered float applies to this change.
- Print only a valid, self-contained owner summary. In print mode hide form controls, action buttons, errors, and empty-state guidance. Use US Letter portrait as the target page, high-contrast ink-friendly styles, visible labels/amounts, and page-break rules that keep each chart and its legend/amounts together. Do not rely on background colors to convey meaning.

#### Stage 5 owners and acceptance checks

| Stage | Owner | Browser/print acceptance check | Status |
|---|---|---|---|
| Print-ready owner summary | User 1: cost comparison and visuals; User 2: finish-date/timeline calculation; User 3: integration and print layout | With valid synthetic data, verify all fields, formulas, exact amounts, chart labels, float assumption, and date arithmetic in the browser. Open print preview at US Letter portrait; confirm the form is hidden, the complete summary prints without clipping or blank pages, labels remain readable in grayscale, charts remain with their amounts/legends, and all values match the screen. Verify invalid/blank fields do not print stale results. | Approved by the team; pending implementation and acceptance checks. |

#### Function boundaries for coordination before implementation

- Reuse `calculateCost({ materialCostCents, laborCostCents, baselineBudgetCents, delayCostPerDayCents, netDelayDays })`. Its success result contains `totalCents` (direct material/labor cost), `scheduleCostCents`, `totalCostIncreaseCents`, component cents, `baselineBudgetCents`, and `revisedBudgetCents`; omitted baseline or schedule-cost inputs default to zero for existing callers. Reject invalid or unsafe totals.
- Reuse `calculateScheduleImpact({ plannedFinishDate, requestedDelayDays, availableFloatDays })`. Its success result contains `floatUsedDays`, `netDelayDays`, and `revisedFinishDate`; do not derive one combined revised date from the sum of per-order days.
- `renderCostVisual(costResult)` receives the success object from `calculateCost`; both budget bars share a scale based on the greater of baseline and revised cents, while exact amounts and direct increase are text.
- User 3 owns final form wiring, owner-summary integration, and print CSS. User 1 and User 2 coordinate changes to their respective cost and schedule functions with User 3 before integration.

#### Additional validation cases

| Case | Inputs | Independent expected result | Verification |
|---|---|---|---|
| V4: Baseline/revised summary | Change name `Lobby finish revision`; baseline USD `250000.00`; material USD `125.50`; labor USD `74.25`; delay rate USD `250.00` per calendar day; planned finish `2026-01-31`; requested delay/float `8/5` calendar days. | Direct increase `12550 + 7425 = 19975` cents (`$199.75 USD`); schedule cost `3 * 25000 = 75000` cents (`$750.00 USD`); total increase `94975` cents (`$949.75 USD`); revised budget `25000000 + 94975 = 25094975` cents (`$250,949.75 USD`); net delay `3` calendar days; revised finish `2026-02-03`. | Compare pure-function values and browser summary to the hand calculation. |
| V5: Zero and small values | Baseline USD `0.00`; material USD `0.10`; labor USD `0.20`; delay rate USD `250.00` per calendar day; any valid planned finish; requested delay/float `0/0`. Also test material, labor, and delay rate all as zero. | Revised budget is `$0.30 USD` for the first case and `$0.00 USD` for the second; schedule cost is zero and revised finish equals planned finish when net delay is zero. | Confirm exact labels remain legible and zero/small bars are not misleading. |
| V6: Print preview | V4 valid summary, US Letter portrait. | Print contains the same change name, baseline/revised amounts and dates, cost breakdown, timeline, and float assumption as the screen; no form controls, stale results, clipping, or color-only information. | Browser print-preview inspection; record observed page count and any layout defects. |
| V7: Schedule delay cost | Material USD `125.50`; labor USD `74.25`; rate USD `250.00` per calendar day; requested/float `8/5` calendar days; baseline USD `250000.00`. | Net delay `max(0, 8 - 5) = 3` days; schedule cost `3 * 25000 = 75000` cents; direct cost `19975` cents; total increase `94975` cents; revised budget `25094975` cents. For requested/float `3/5` or `5/5`, schedule cost is zero. | Exercise pure functions and form; confirm only net delay is charged and the revised amount includes that cost. |

The per-order date and timeline behavior is verified in the interactive calculator. Baseline-budget and print-ready owner-summary checks are pending, and no print preview has been performed.

### Proposed index.html edit regions

The following boundaries reduce conflicts in the shared file and were used for this coordinated V1:

- **User 3:** document shell, shared styles, page structure, accessibility, and integration/event wiring.
- **User 1:** cost calculation function and cost-specific result rendering.
- **User 2:** schedule calculation function and schedule-specific result rendering.
- **Shared boundary:** User 3 owns final integration; User 1 and User 2 coordinate changes to shared markup, styles, or event wiring with User 3 first.

### Proposed JavaScript contract

The current implementation extends the V1 cost contract with Stage 3 date handling and multi-change-order rows. Function and result names are implementation choices; the team may revise them during review.

| Item | Candidate for team discussion | Status |
|---|---|---|
| Input keys | A shared project planned finish date is required. Each change-order row requires `materialCostCents`, `laborCostCents`, `delayCostPerDayCents`, `requestedDelayDays`, and `availableFloatDays`. `calculateCost` also receives that row's `netDelayDays` from its schedule result. | Implemented. |
| Money and date formats | Parse USD text with up to two decimal places into integer cents; display USD with two decimal places. Validate the planned finish date as a real ISO calendar date and add net days using date-only arithmetic. | Implemented. |
| Function names | `calculateCost(inputs)` and `calculateScheduleImpact(inputs)`, independent of DOM rendering and exposed for browser-console testing. | Implemented. |
| Result and error shapes | `calculateCost` success includes direct `totalCents`, `scheduleCostCents`, `totalCostIncreaseCents`, and `revisedBudgetCents`; schedule success includes `floatUsedDays`, `netDelayDays`, and that order's `revisedFinishDate`. The form displays each order and totals costs and individual net-delay days, without a combined revised date. Error: `{ ok: false, error: { code, message, field } }`. | Implemented. |
| Error and empty states | Blank inputs are required; reject malformed money, more than two decimal places, negative values, fractional days, and values beyond safe integer representation. Show field errors, clear stale results on edits, and start with an empty state. | Implemented. |
| Pre-integration exercise | Call each pure function independently with synthetic fixtures, compare against the hand calculations below, then verify the same values through the form. | Browser function and form checks passed. |

### Validation case register

V1-V3 use synthetic data. Expected results are independent hand calculations from the V1 formulas, and the functions and form were exercised in a browser.

| Case | Proposed coverage | Inputs | Synthetic source | Independent expected arithmetic or calendar count | Verification method |
|---|---|---|---|---|---|
| V1 | Direct cost and zero-cost boundary. | Material USD `125.50`, labor USD `74.25`, delay rate USD `0.00/day`, requested/float `0/0`; boundary case uses USD `0.00` for all costs. | Synthetic fixture authored in this spec. | Direct cost `12550 + 7425 = 19975` cents, displayed as `$199.75 USD`; zero costs display `$0.00 USD`. | Call `calculateCost`, then enter the same values in one browser row and compare the result. Passed. |
| V2 | Requested delay below, equal to, and above available float. | Requested/float calendar days: `3/5`, `5/5`, and `8/5`; use a valid USD `0.00/day` rate in the form. | Synthetic schedule fixture authored in this spec. | `max(0, 3 - 5) = 0`, `max(0, 5 - 5) = 0`, and `max(0, 8 - 5) = 3` calendar days. | Call `calculateScheduleImpact`, then submit `8` requested calendar days and `5` available float calendar days in one browser row. Passed. |
| V3 | Invalid inputs, initial empty state, and stale-result clearing. | Blank cost; USD `1.001`; negative cost; negative, fractional, and blank schedule values. | Synthetic invalid values authored in this spec. | Each invalid submission returns a structured error, displays field/form guidance, and shows no estimate. Editing after a valid result hides the stale result. | Browser form checks for invalid USD precision, negative function input, empty state, and clearing after input. Passed. |
| V8 | Per-change-order results, independent revised finish dates, and total change-order costs/days. | Planned finish `2026-01-31`. Change order 1: material USD `125.50`, labor USD `74.25`, rate USD `250.00/day`, requested/float `8/5`. Change order 2: material USD `1.00`, labor USD `2.00`, rate USD `100.00/day`, requested/float `5/5`. | Order 1: direct `$199.75`, schedule `$750.00`, total `$949.75`, net 3 days, revised finish `2026-02-03` if it applies alone. Order 2: direct `$3.00`, schedule `$0.00`, total `$3.00`, net 0 days, revised finish `2026-01-31` if it applies alone. Sum: direct `$202.75`, schedule `$750.00`, total/revised `$952.75`, individual net days 3; no combined revised date. | Browser form checked two per-order results and dates, aggregate results, and absence of an aggregate revised date. Passed. |

### Missing items and design submission checklist

The minimal V1 checklist records completed items and remaining release work:

- [x] Confirm stage owners, browser checks, and team coordination for minimal V1.
- [x] Document the `index.html` edit regions and shared integration boundary.
- [x] Define required input keys, controls, units, blank defaults, valid formats, and invalid-input behavior.
- [x] Define integer-cent handling, USD display, and calendar-day rules; V1 does not perform date arithmetic.
- [x] Define calculation function names, result shapes, and error states.
- [x] Exercise pure calculation functions before checking the form integration.
- [x] Complete V1-V3 with synthetic inputs, independent expected results, and browser verification.
- [x] Specify direct-cost/net-delay labels, empty/error states, and narrow-phone layout; charts, timelines, and revised finish dates are not part of V1.
- [x] Record minimal V1 exclusions: taxes, markup, dates, charts/timelines, accounts, saved estimates, integrations, full critical-path analysis, automatic approval, and contract generation.
- [ ] Record any additional team review of implementation choices; User 1's Design Review rationale is still not supplied.
- [x] Run and record direct-browser acceptance checks. GitHub Pages publication remains unverified.

## Stage 3 schedule date and timeline extension

Stage 3 extends User 2's schedule-owned region after the mockup, cost, and V1 schedule stages were accepted. It adds a planned finish date and compares it with the revised finish date derived from net calendar days. For multiple change orders, each date is calculated independently using the shared planned finish; no combined revised finish date is calculated. It does not perform critical-path analysis or use working-day calendars.

- `validateCalendarDate(value)` accepts only real Gregorian dates formatted `YYYY-MM-DD`, with years 0001 through 9999.
- `validateCalendarDays(value, label)` accepts non-negative whole calendar-day counts within JavaScript's safe integer range. Fractions, negatives, nonnumeric values, and unsafe integers are errors.
- `addCalendarDays(date, days)` adds calendar days using date-only UTC fields and returns a date-only `YYYY-MM-DD` value; it does not parse timestamps or apply local time zones.
- `calculateScheduleImpact({ plannedFinishDate, requestedDelayDays, availableFloatDays })` computes `floatUsedDays = min(requestedDelayDays, availableFloatDays)`, `netDelayDays = requestedDelayDays - floatUsedDays`, and `revisedFinishDate = plannedFinishDate + netDelayDays`.
- The successful calculation returns `{ ok: true, plannedFinishDate, requestedDelayDays, availableFloatDays, floatUsedDays, netDelayDays, revisedFinishDate }`. Invalid input returns the existing structured `{ ok: false, error: { code, message, field } }` shape.
- Each change-order timeline places planned and revised finish markers on the same two-date scale. If both dates coincide, both markers share the midpoint and an explicit note explains the overlap.
- The rendered schedule details are labeled requested delay, float used, and net days added. Cost behavior is outside this extension.

### Stage 3 independent validation

| Case | Inputs | Expected result | Independent check |
|---|---|---|---|
| S3-1 | Planned finish `2026-01-31`; requested/available float `8/5` calendar days. | Float used `5`; net days added `3`; revised finish `2026-02-03`. | `min(8, 5) = 5`; `8 - 5 = 3`; January 31 plus three calendar days is February 3, 2026. |
| S3-2 | Planned finish `2026-01-31`; requested/available float `3/5` calendar days. | Float used `3`; net days added `0`; revised finish equals planned finish. Timeline note appears and both markers are at 50%. | `min(3, 5) = 3`; `3 - 3 = 0`; adding zero days preserves the input date. |
| S3-3 | Planned finish `2024-02-28`; requested/available float `1/0` calendar days. | Revised finish `2024-02-29`. | 2024 is a leap year; adding one calendar day crosses to February 29. |
| S3-4 | Impossible date `2025-02-29`, year `0000`, fractional day `1.5`, negative day `-1`, blank date, and an addition past `9999-12-31`. | Each invalid input returns a structured error; no estimate or timeline is shown. | Calendar validation rejects non-existent dates and unsupported years; day validation rejects fractional and negative counts; date addition rejects years past the supported range. |

The schedule functions can be checked independently from the browser console using the examples in [README.md](./README.md#user-2-schedule-stage). Browser layout acceptance still requires checking the integrated page at desktop and narrow-phone widths.

## Setup scope

The initial setup stage is complete. Team approval was confirmed for a minimal V1 that combines the mockup and calculator in the root `index.html`. The page uses plain HTML, CSS, and JavaScript and opens directly in a browser.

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
4. Confirm `index.html` is a single-file plain HTML/CSS/JavaScript V1 app and its visible inputs and results match the approved V1 scope.
5. Confirm the active prompt log contains the submitted prompt verbatim, changes, checks run, unverified checks, and outcome.
6. Confirm each chat archive is clearly marked as awaiting real exports; do not fabricate conversation transcripts.

Record which repository cases and V1-V3 app checks were run and their outcomes in the active teammate log. GitHub Pages publication remains unverified until deployed.

## Historical calculator concept

The following concept was discussed before the setup-stage scope was written. It is historical background; the approved V1 implementation decisions above now define the active behavior.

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
