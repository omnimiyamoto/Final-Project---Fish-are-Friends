# Construction Change Order Cost Calculator - Setup Spec

## Purpose

Help a contractor explain to an owner how a proposed construction change affects direct material and labor costs and net schedule delay. Available float is schedule time available to absorb a delay. Minimal V1 reports net delay after float and does not calculate a revised finish date. A team-approved next stage adds a print-ready owner summary with baseline/revised budget and finish comparisons.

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
| User 2, 2026-11-30 | Design Review audit: Compare numbered team logs with this table and record each real suggestion, decision, and reason without inferring consensus. | Pending team check. | User 1's Purpose decision is reflected in the table, its reason is still pending, User 2 decisions remain pending, and User 3's Option B proposal is recorded below with approval still pending. |
| User 2, 2026-11-30 | Minimal V1: Implement the direct-cost and net-delay calculator with a shared single-page interface. | User 2 confirmed team approval to implement and integrate all sections. V1 direct cost is material plus labor; net delay is `max(0, requested delay - available float)`. Use calendar-day inputs, user-entered float, and report net duration only. | User 2 selected minimal V1 and both formulas, and confirmed team coordination. These decisions resolve the V1 calculation and schedule-output questions; broader product decisions remain open. |
| User 2, 2026-11-30 | V1 inputs, interface, and errors: Define the shared input keys, integer-cent handling, function names, result/error shapes, blank state, and invalid-data behavior. | V1 implementation uses required blank-by-default inputs; USD amounts are parsed to integer cents; delay and float are non-negative whole calendar days. Calculation functions return structured success/error values and are callable independently before UI integration. | These are implementation choices needed for the authorized V1. Inputs are labeled, errors are shown, and stale results are cleared on edits. |
| User 2, 2026-11-30 | V1 validation: Fill V1-V3 with synthetic inputs, independently calculated expected results, and browser/function verification. | V1-V3 are defined below with hand-checkable expected values and browser verification. | Fixtures are synthetic and expected values are independently calculated from the approved V1 formulas. |
| User 1 (Jakob), 2026-12-01 | Design a print-ready owner summary with the change name, baseline, revised costs and finish, material/labor visual, timeline, and float assumption. Define behavior, spec updates, and print-preview checks before coding. | Approved as proposed: require the change name, baseline budget, and planned finish date; calculate revised budget as baseline plus direct materials/labor and revised finish as planned finish plus net delay after available float; show exact cost values, material/labor visual, delay timeline, and float assumption in a print-ready owner summary. | The owner needs a clear comparison of project baseline and revised budget/finish; the approved inputs and formulas make those comparisons calculable. |
| User 3, 2026-12-02 | Propose an optional Option B comparison using the same baseline; define shared scales, exact cost/date differences, ties, partial-B behavior, print output, and a synthetic electrical-substitution case. | The current User 3 requested a local implementation for review. Explicit team approval from User 1 and User 2 for their assigned comparison scales/timeline, and approval to merge, remain pending. | Consistent shared inputs and comparison rules are needed to prevent misleading visual scales, incomplete comparisons, or implied overall winners. |

Earlier Pending entries record the review state before the relevant approvals. The decisions above resolve technical items for minimal V1 and the owner-summary extension. Option B remains provisional pending the owner approvals recorded above; owner approval workflow and unrelated future features remain pending.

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
| Cost calculation | User 1 | Exercise `calculateCost` with V1 before connecting it to the UI; confirm the browser-rendered amount and validation state match the independent expected answer in integer cents and USD. | Approved for minimal V1; browser check run for this implementation. |
| Schedule calculation | User 2 | Exercise `calculateScheduleImpact` with V2 before connecting it to the UI; confirm the rendered net delay matches the independently calculated calendar-day result. | Approved for minimal V1; browser check run for this implementation. |
| Integration and release check | User 3, with User 1 and User 2 verifying their features | Open the integrated page directly in a browser. Run V1-V3 at desktop and narrow-phone widths; confirm labels, outputs, errors, empty states, and no horizontal overflow or runtime errors. | Approved for minimal V1; direct-browser checks run. GitHub Pages publication remains unverified. |

### Approved next stage: Print-ready owner summary

The team approved this extension on 2026-12-01. Stage 5 is implemented locally. Browser checks V4-V5 and print-media visibility pass, but the actual US Letter print-preview check V6 remains unverified.

#### Behavior and inputs

- Require a trimmed, non-empty change name.
- Add a required baseline project budget in USD. Parse it with the existing non-negative, up-to-two-decimal-place money rules and represent it in integer cents.
- Add a required planned finish date using an ISO calendar date (`YYYY-MM-DD`). Do not interpret the date as a time or apply a timezone.
- Continue to require material cost, labor cost, requested delay, and available float from V1. Delay and float remain non-negative whole calendar days.
- Keep direct cost equal to material plus labor. Calculate revised budget as `baselineBudgetCents + materialCostCents + laborCostCents`, rejecting any unsafe integer result.
- Keep net delay equal to `max(0, requestedDelayDays - availableFloatDays)` and float absorbed equal to `min(requestedDelayDays, availableFloatDays)`. Calculate revised finish by adding net delay calendar days to planned finish using Gregorian date-only arithmetic. Weekends and holidays are not excluded.
- Blank or invalid required values show field-specific errors and no stale or printable estimate.

#### Owner summary and print behavior

- Show the change name, baseline budget, direct cost increase, revised budget, planned finish, revised finish, requested delay, float absorbed, and net delay. Keep exact USD amounts and calendar-day units beside their visuals.
- Show materials and labor as a stacked cost visual; show baseline and revised budgets on a shared scale. Exact labels remain visible so zero and small increases are legible and values do not depend on color alone.
- Show a delay timeline that distinguishes requested delay, time absorbed by available float, and net delay, with planned and revised finish dates.
- State the float assumption plainly: available float is schedule time available to absorb a delay; the estimate assumes entered float applies to this change.
- Print only a valid, self-contained owner summary. In print mode hide form controls, action buttons, errors, and empty-state guidance. Use US Letter portrait as the target page, high-contrast ink-friendly styles, visible labels/amounts, and page-break rules that keep each chart and its legend/amounts together. Do not rely on background colors to convey meaning.

#### Stage 5 owners and acceptance checks

| Stage | Owner | Browser/print acceptance check | Status |
|---|---|---|---|
| Print-ready owner summary | User 1: cost comparison and visuals; User 2: finish-date/timeline calculation; User 3: integration and print layout | With valid synthetic data, verify all fields, formulas, exact amounts, chart labels, float assumption, and date arithmetic in the browser. Open print preview at US Letter portrait; confirm the form is hidden, the complete summary prints without clipping or blank pages, labels remain readable in grayscale, charts remain with their amounts/legends, and all values match the screen. Verify invalid/blank fields do not print stale results. | Implemented; V4-V5 and print-media visibility checks pass. Actual US Letter print-preview pagination, clipping, and grayscale checks remain unverified. |

#### Function boundaries for coordination before implementation

- Reuse `calculateCost({ materialCostCents, laborCostCents, baselineBudgetCents })`. Its success result contains `totalCents`, component cents, `baselineBudgetCents`, and `revisedBudgetCents`; reject invalid or unsafe totals.
- Reuse the existing `calculateScheduleImpact({ plannedFinishDate, requestedDelayDays, availableFloatDays })`. Its success result contains requested/available/used float, `netDelayDays`, and both ISO date-only finish values; it already uses the date-only `addCalendarDays` helper. Do not add a second date calculation or duplicate the schedule formula.
- `renderCostVisual(costResult)` receives the success object from `calculateCost`; both budget bars share a scale based on the greater of baseline and revised cents, while exact amounts and direct increase are text.
- User 3 owns final form wiring, owner-summary integration, and print CSS. User 1 and User 2 coordinate changes to their respective cost and schedule functions with User 3 before integration.

#### Additional validation cases

| Case | Inputs | Independent expected result | Verification |
|---|---|---|---|
| V4: Baseline/revised summary | Change name `Lobby finish revision`; baseline USD `250000.00`; material USD `125.50`; labor USD `74.25`; planned finish `2026-01-31`; requested delay/float `8/5` calendar days. | Direct increase `12550 + 7425 = 19975` cents (`$199.75 USD`); revised budget `25000000 + 19975 = 25019975` cents (`$250,199.75 USD`); net delay `3` calendar days; revised finish `2026-02-03`. | Compare pure-function values and browser summary to the hand calculation. |
| V5: Zero and small values | Baseline USD `0.00`; material USD `0.10`; labor USD `0.20`; any valid planned finish; requested delay/float `0/0`. Also test all three costs as zero. | Revised budget is `$0.30 USD` for the first case and `$0.00 USD` for the second; revised finish equals planned finish when net delay is zero. | Confirm exact labels remain legible and zero/small bars are not misleading. |
| V6: Print preview | V4 valid summary, US Letter portrait. | Print contains the same change name, baseline/revised amounts and dates, cost breakdown, timeline, and float assumption as the screen; no form controls, stale results, clipping, or color-only information. | **Unverified:** actual preview and page count are not available in the current browser. Print-media visibility and stale-result gating pass. |

V4-V5 and print-media visibility checks pass. Actual US Letter print-preview pagination, clipping, and grayscale output remain unverified because the browser could not generate a PDF.

### Provisional Stage 6: Option B comparison

The current User 3 requested a local Option B implementation for review, but explicit team approval from User 1 and User 2 for their assigned comparison scales/timeline is not recorded and remains pending. Stage 5's actual print-preview check V6 is also still unverified, so the original Stage 6 prerequisite is not fully accepted. Do not treat this local implementation as team-approved or merge it until these checks and approvals are resolved.

The demo loads the original Step 6A input with Option A float at `2` calendar days. The Step 7 live demonstration changes A's float from `2` to `5` calendar days; cost remains unchanged, and both options then finish on the shared planned date.

#### Inputs and calculation behavior

- Keep Option A as the required estimate. Option B is optional and is enabled explicitly by the user.
- Enter the change name, baseline budget, and planned finish date once; these shared project values apply to both options. Do not allow separate baselines or planned finish dates for Option B.
- Keep separate material cost, labor cost, requested delay, and available float inputs for each option. Reuse `calculateCost`, `calculateScheduleImpact`, and the approved date-only finish calculation independently for A and B; do not duplicate formulas.
- Calculate each revised budget from the same baseline. Calculate each revised finish from the same planned finish and that option's net delay after float.
- Derive the cost difference from exact integer cents and the finish-date difference from exact calendar dates. Display the dollar difference in USD and the finish difference in calendar days. If showing relative increases, calculate each against the shared baseline and distinguish percentage points from percent.
- Compare cost and finish separately. A tie in one dimension is not an overall tie if the other dimension differs. Determine ties from exact cents or exact dates, not rounded labels; label tied dimensions plainly and do not assign an overall winner or composite score.

#### Comparison scales and visuals

- Use one shared direct-cost scale for both material/labor stacks, based on the greater of the two direct-cost increases. Segment lengths represent each component's actual amount on that scale; do not independently normalize each option to fill its bar. Keep exact material, labor, and total labels visible.
- Use a separate shared project-budget scale for the common baseline and both revised budgets, based on the greatest of those three amounts. Keep exact baseline and revised USD labels visible.
- Show both schedule lanes on the same calendar-day timeline, anchored to the shared planned finish and extending through the latest revised finish. Keep each option's requested delay, float absorbed, net delay, planned finish, and revised finish labeled with units; do not rescale each option's timeline independently.
- Keep exact labels and meanings available without relying on color. If markers or bars overlap because values tie, retain labels for both options and identify the tie.

#### Optional and partial Option B behavior

- With Option B not enabled, show and print the valid Option A owner summary as a single-option estimate.
- When Option B is enabled, require all four Option B-specific fields to be valid before showing any B result or A-versus-B comparison. Show field-level errors for missing or invalid B fields. Preserve a valid Option A result, but hide B results and comparison differences until B is complete.
- If Option B is enabled but incomplete or invalid, withhold the printable owner summary rather than silently printing an A-only summary that omits the user's in-progress comparison. Restore A-only output when the user clears or disables Option B.

#### Print behavior

- If Option B is not enabled, print the existing valid Option A summary.
- If Option B is complete and valid, print both options, the shared baseline and planned finish, exact option values, shared-scale visuals, exact dollar and calendar-day differences, and any dimension-specific tie labels.
- If Option B is enabled but incomplete or invalid, print neither stale B results nor an A-only summary; require the user to complete or clear Option B first.

#### Stage 6 owners and acceptance checks

| Stage | Owner | Browser/print acceptance check | Status |
|---|---|---|---|
| Optional Option B comparison | User 1: cost comparison/scales; User 2: schedule comparison/timeline; User 3: form integration and print layout | Verify V7-V9, shared scales, exact deltas, ties, partial-B retention, reset, print gating, and V1-V6 regressions in the browser. Actual print-preview pagination and deployed behavior remain separate checks. | Implemented locally for review; V7-V9 and V1-V6 browser checks pass. User 1/User 2 approval and actual V6 print preview remain pending; public deployment is unverified. |

#### Comparison validation cases

| Case | Inputs | Independent expected result | Verification |
|---|---|---|---|
| V7: Electrical substitution and Step 7 live demo | Shared baseline `$50,000.00 USD`; shared planned finish `2026-12-18`. A: materials `$1,200.50 USD`, labor `$799.50 USD`, requested delay `5` calendar days, float `2` calendar days. B: materials `$1,900.00 USD`, labor `$850.00 USD`, requested delay `2` calendar days, float `2` calendar days. | Initial Load Demo: A increase `$2,000.00 USD`, revised budget `$52,000.00 USD` (`4.00%` above baseline), net delay `3` calendar days, finish `2026-12-21`. B increase `$2,750.00 USD`, revised budget `$52,750.00 USD` (`5.50%` above baseline), net delay `0`, finish `2026-12-18`. A costs `$750.00 USD` less; B finishes `3` calendar days earlier; B's increase is `1.50` percentage points higher. After changing A float from `2` to `5` calendar days, A's net delay becomes `0` and both finish `2026-12-18`; the `$750.00 USD` cost difference is unchanged. Shared direct-cost scale maximum: `$2,750.00 USD` (A total `72.7273%`, B total `100%`). Shared budget scale maximum: `$52,750.00 USD` (baseline `94.7867%`, A revised `98.5782%`, B revised `100%`). | Load Demo must start A at `2` calendar days of float. Compare initial values, then edit A to `5` calendar days and recalculate; confirm the finish tie and unchanged cost winner/difference. Print media includes both complete options and differences. |
| V8: Ties and partial Option B | First, set B's materials, labor, requested delay, and float equal to A's V7 inputs. Then leave only B's material field filled and submit. | Equal A/B values produce a `$0.00 USD` cost difference and `0` calendar days' finish difference, labeled as dimension-specific ties with no overall winner. With partial B, show B field errors, retain valid A results, hide B results/differences, and withhold print until B is completed or cleared. Disabling B restores the printable A-only summary; Clear resets both options. | Verify exact tie labels and overlapping visual labels; verify A retention, B suppression, print gating, clearing B, and full reset. |
| V9: Swapped non-tie pair | Use the original schedule pair: A has materials `$1,200.50 USD`, labor `$799.50 USD`, delay/float `5/2` calendar days; B has materials `$1,900.00 USD`, labor `$850.00 USD`, delay/float `2/2` calendar days. Then swap all option-specific inputs. Both use the V7 baseline and planned finish. | Before swapping, A costs `$750.00 USD` less and B finishes `3` calendar days earlier. After swapping, B costs `$750.00 USD` less and A finishes `3` calendar days earlier. Difference magnitudes remain `$750.00 USD` and `3` calendar days. | Confirm each winner reverses and both exact difference magnitudes remain unchanged. |

### index.html edit regions

The following boundaries reduce conflicts in the shared file. Stage 6 chart/timeline changes remain subject to the pending User 1/User 2 review noted above:

- **User 3:** document shell, shared styles, page structure, accessibility, and integration/event wiring.
- **User 1:** cost calculation function and cost-specific result rendering.
- **User 2:** schedule calculation function and schedule-specific result rendering.
- **Shared boundary:** User 3 owns final integration; User 1 and User 2 coordinate changes to shared markup, styles, or event wiring with User 3 first.

### V1 JavaScript contract

The following V1 contract is implemented. Function and result names are implementation choices; the team may revise them during review.

| Item | Candidate for team discussion | Status |
|---|---|---|
| Input keys | `materialCostCents`, `laborCostCents`, `requestedDelayDays`, and `availableFloatDays`; all are required for calculation. | Implemented. |
| Money and date formats | Parse USD text with up to two decimal places into integer cents; display USD with two decimal places. V1 has no date input or date calculation. | Implemented. |
| Function names | `calculateCost(inputs)` and `calculateScheduleImpact(inputs)`, independent of DOM rendering and exposed for browser-console testing. | Implemented. |
| Result and error shapes | Success: `{ ok: true, totalCents }` or `{ ok: true, netDelayDays }`. Error: `{ ok: false, error: { code, message, field } }`. | Implemented. |
| Error and empty states | Blank inputs are required; reject malformed money, more than two decimal places, negative values, fractional days, and values beyond safe integer representation. Show field errors, clear stale results on edits, and start with an empty state. | Implemented. |
| Pre-integration exercise | Call each pure function independently with synthetic fixtures, compare against the hand calculations below, then verify the same values through the form. | Browser function and form checks passed. |

### Validation case register

V1-V3 use synthetic data. Expected results are independent hand calculations from the V1 formulas, and the functions and form were exercised in a browser.

| Case | Proposed coverage | Inputs | Synthetic source | Independent expected arithmetic or calendar count | Verification method |
|---|---|---|---|---|---|
| V1 | Direct cost and zero-cost boundary. | Material USD `125.50`, labor USD `74.25`; boundary case uses USD `0.00` for both. | Synthetic fixture authored in this spec. | `12550 + 7425 = 19975` cents, displayed as `$199.75 USD`; zero plus zero displays `$0.00 USD`. | Call `calculateCost`, then enter the same values in the browser form and compare the result. Passed. |
| V2 | Requested delay below, equal to, and above available float. | Requested/float calendar days: `3/5`, `5/5`, and `8/5`. | Synthetic schedule fixture authored in this spec. | `max(0, 3 - 5) = 0`, `max(0, 5 - 5) = 0`, and `max(0, 8 - 5) = 3` calendar days. | Call `calculateScheduleImpact`, then submit `8` requested calendar days and `5` available float calendar days in the browser form. Passed. |
| V3 | Invalid inputs, initial empty state, and stale-result clearing. | Blank cost; USD `1.001`; negative cost; negative, fractional, and blank schedule values. | Synthetic invalid values authored in this spec. | Each invalid submission returns a structured error, displays field/form guidance, and shows no estimate. Editing after a valid result hides the stale result. | Browser form checks for invalid USD precision, negative function input, empty state, and clearing after input. Passed. |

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

Stage 3 extends User 2's schedule-owned region after the mockup, cost, and V1 schedule stages were accepted. It adds a planned finish date and compares it with the revised finish date derived from net calendar days. It does not perform critical-path analysis or use working-day calendars.

- `validateCalendarDate(value)` accepts only real Gregorian dates formatted `YYYY-MM-DD`, with years 0001 through 9999.
- `validateCalendarDays(value, label)` accepts non-negative whole calendar-day counts within JavaScript's safe integer range. Fractions, negatives, nonnumeric values, and unsafe integers are errors.
- `addCalendarDays(date, days)` adds calendar days using date-only UTC fields and returns a date-only `YYYY-MM-DD` value; it does not parse timestamps or apply local time zones.
- `calculateScheduleImpact({ plannedFinishDate, requestedDelayDays, availableFloatDays })` computes `floatUsedDays = min(requestedDelayDays, availableFloatDays)`, `netDelayDays = requestedDelayDays - floatUsedDays`, and `revisedFinishDate = plannedFinishDate + netDelayDays`.
- The successful calculation returns `{ ok: true, plannedFinishDate, requestedDelayDays, availableFloatDays, floatUsedDays, netDelayDays, revisedFinishDate }`. Invalid input returns the existing structured `{ ok: false, error: { code, message, field } }` shape.
- The timeline places planned and revised finish markers on the same two-date scale. If both dates coincide, both markers share the midpoint and an explicit note explains the overlap.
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
