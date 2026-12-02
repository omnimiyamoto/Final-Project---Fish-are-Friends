# Integrated App Validation: V1-V6 (Stage 5)

## Scope and sources

These are browser checks of the merged root `index.html`, using the synthetic inputs and independent hand calculations in [`spec.md`](../spec.md). Cost expectations use the approved integer-cent formula and chart contract recorded in [`cost.md`](./cost.md); schedule expectations use the float/date formula and timeline contract in [`schedule.md`](./schedule.md). The fixtures are synthetic and are not project estimates.

The original V1-V3 results below predate Stage 5's required change-name and baseline-budget inputs. The Stage 5 regression and current-form reproduction steps are recorded at the end of this report. The app was opened directly from the workspace in the shared browser. Standard runs used a `1280 × 900` CSS-pixel viewport; narrow-screen runs used `390 × 844` and `320 × 740` CSS pixels.

## V1 — Cost calculation and rendering

| Source and inputs | Independent expected result | Observed result | Status |
|---|---|---|---|
| `spec.md` V1; material `$125.50 USD`, labor `$74.25 USD`, zero baseline. | `12550 + 7425 = 19975` cents; direct increase and revised amount `$199.75 USD`. Material share `12550 / 19975 × 100 = 62.8285%` (rounded to four decimal places); labor share `7425 / 19975 × 100 = 37.1715%`. | Form showed `$199.75 USD`, materials `$125.50 USD`, labor `$74.25 USD`, baseline `$0.00 USD`, revised `$199.75 USD`; bar widths were `62.8285%` and `37.1715%`. | **PASS** |
| `spec.md` V1 zero-cost boundary; material `$0.00 USD`, labor `$0.00 USD`, zero baseline. | `0 + 0 = 0` cents; direct increase and revised amount `$0.00 USD`; both cost-bar widths `0%`. | Form showed `$0.00 USD`; material, labor, baseline, and revised bars were all `0%`. | **PASS** |

### User 1 cost-rendering review

`renderCostVisual` displayed exact USD amounts from the `calculateCost` result. For the standard V1 case, the stacked material/labor widths matched their integer-cent proportions, and the budget bars displayed the zero baseline at `0%` and revised amount at `100%`. The labels remained visible independently of the bar colors.

The integrated form currently passes a zero-cent baseline to the existing calculator. The nonzero baseline input and print-ready owner-summary checks belong to the approved, not-yet-implemented Stage 5; they were not inferred or tested here.

## V2 — Float boundaries and schedule markers

| Source and inputs | Independent expected result | Observed result | Status |
|---|---|---|---|
| `spec.md` V2; planned finish `2026-06-15`, requested delay `3` calendar days, float `5` calendar days. | Float used `min(3, 5) = 3` calendar days; net delay `max(0, 3 - 5) = 0` calendar days; revised finish unchanged. Both markers at `50%`; coincident-date note visible. | Form showed `3` calendar days requested, `3` calendar days used, `0` calendar days net; both dates were `2026-06-15`, markers were `50%`, and the note was visible. | **PASS** |
| `spec.md` V2; planned finish `2026-06-15`, requested delay `5` calendar days, float `5` calendar days. | Float used `5` calendar days; net delay `0` calendar days; revised finish unchanged. Both markers at `50%`; coincident-date note visible. | Form showed `5` calendar days requested and used, `0` calendar days net; dates matched, markers were `50%`, and the note was visible. | **PASS** |
| `spec.md` V2/S3-1; planned finish `2026-01-31`, requested delay `8` calendar days, float `5` calendar days. | Float used `5` calendar days; net delay `3` calendar days; revised finish `2026-02-03`. Planned/revised markers at `0%`/`100%`; coincident note hidden. | Form showed `5` calendar days used, `3` calendar days net, revised finish `2026-02-03`; markers were `0%`/`100%`, note hidden. | **PASS** |

## V3 — Invalid input and stale-result behavior

| Source and inputs | Independent expected result | Observed result | Status |
|---|---|---|---|
| `spec.md` V3; submit with all five form fields blank. | Required fields receive field-level errors; no estimate is shown. | All five fields had `aria-invalid="true"` and field messages; results remained hidden and the form alert appeared. | **PASS** |
| `spec.md` V3; after a valid estimate, change material input to `1.001` USD and submit; keep schedule values valid. | Reject more than two decimal places. Clear cost results that depend on the invalid value; retain valid schedule results. | Cost section hid on edit and remained hidden after submit; material field error appeared; schedule section and its valid result remained visible. | **PASS** |
| `spec.md` V3; material input `-1` USD with other fields valid. Also call `calculateCost({ materialCostCents: -1, laborCostCents: 0 })`. | Reject negative USD input; the pure calculator returns a structured error for negative cents. | Form showed a material field error and hid cost results while retaining schedule results. Function returned `ok: false`, code `INVALID_MATERIAL_COST`. | **PASS** |
| `spec.md` V3; requested delay `-1`, `1.5`, and blank, with cost and other schedule values valid. | Reject negative, fractional, and blank calendar-day values; hide dependent schedule results while retaining valid cost results. | Each input produced a requested-delay field error; schedule results hid and cost results remained visible. | **PASS** |

## Small-value cost check

| Source and inputs | Independent expected result | Observed result | Status |
|---|---|---|---|
| Small-value case in [`cost.md`](./cost.md); material `$0.10 USD` (`10` cents), labor `$0.20 USD` (`20` cents), zero baseline, zero-day schedule. | `10 + 20 = 30` cents; direct and revised amounts `$0.30 USD`, not zero. Material/labor widths `33.3333%`/`66.6667%` (four decimal places). | Form showed `$0.30 USD`, `$0.10 USD`, and `$0.20 USD`; widths were `33.3333%`/`66.6667%`; baseline/revised labels were `$0.00 USD`/`$0.30 USD`. The zero-net schedule markers coincided at `50%` with the note visible. | **PASS** |

## Narrow-screen check

| Source and inputs | Independent expected result | Observed result | Status |
|---|---|---|---|
| Responsive acceptance in `spec.md`; `$0.10 USD` material, `$0.20 USD` labor, and V2 above-float values, viewed at `390 × 844` and `320 × 740` CSS pixels. | Form, cost bars, and schedule timeline remain usable with no horizontal overflow; above-float markers remain at `0%`/`100%`. | At both viewport sizes, document scroll width equaled viewport width; results and timeline were visible, cost-bar proportions (`33.3333%`/`66.6667%`) and schedule marker positions matched the desktop run. | **PASS** |

## Failure and retest record

| Run | Actual outcome | Status |
|---|---|---|
| Initial V1 chart assertion compared the mathematical material share (`62.828535…%`) to the browser’s serialized CSS width using an excessively strict `1e-9` percentage-point tolerance. The page reported `62.8285%` material and `37.1715%` labor; the assertion failed only because CSS width serialization rounded to four decimal places. | No visual or arithmetic defect was observed. | **Initial assertion failed (test tolerance)** |
| Retest used a tolerance of `0.0001` percentage points, above the observed four-decimal serialization difference. Re-ran V1, V2, V3, `$0.30 USD`, and narrow-screen checks. | All expected amounts, proportions, field errors, result visibility, and markers matched. | **PASS** |

## Reproduction steps

1. Open the root [`index.html`](../index.html) directly in a browser.
2. For V1, enter material `125.50`, labor `74.25`, planned finish `2026-01-31`, requested delay `8`, and available float `5`; select **Calculate impact**. Compare the direct-cost amount, component labels/bar proportions, `3` calendar days net, and revised finish `2026-02-03`.
3. Repeat with material and labor `0`, requested delay `0`, and float `0`; confirm `$0.00 USD`, zero-width cost bars, coincident `50%` schedule markers, and the overlap note.
4. For V2, enter requested/float pairs `3/5`, `5/5`, and `8/5` calendar days. Confirm net results `0`, `0`, and `3` calendar days; the first two have coincident markers, and the final case moves the revised marker to `100%`.
5. For V3, submit blank fields; then submit a valid estimate and edit material to `1.001` USD or `-1` USD. Confirm field errors, hidden cost results, and retained schedule results. Try requested delay `-1`, `1.5`, and blank; confirm schedule results hide while valid cost results remain.
6. For the cent check, enter material `0.10`, labor `0.20`, and requested/float `0/0`; confirm `$0.30 USD` and the labeled material/labor amounts.
7. Repeat a valid result at `390 × 844` and `320 × 740` CSS pixels; confirm there is no horizontal scrolling and both charts remain visible.

## Unverified

- GitHub Pages deployment and its browser behavior.
- Actual browser print-preview output, page count, clipping, and grayscale print legibility. The integrated browser did not expose print-to-PDF; print-media CSS behavior was verified separately below.

## Stage 5 validation and V1-V3 regression

These are actual browser runs of the Stage 5 implementation. V4-V6 fixtures and acceptance criteria come from [`spec.md`](../spec.md). Cost bars use a shared scale based on the greater of baseline and revised budgets. Currency amounts below are USD; durations are calendar days.

| Source and inputs | Independent expected result | Observed result | Status |
|---|---|---|---|
| `spec.md` V4; change name `Lobby finish revision`; baseline `$250,000.00 USD`; materials `$125.50 USD`; labor `$74.25 USD`; planned finish `2026-01-31`; requested delay/float `8/5` calendar days. | Direct increase `12,550 + 7,425 = 19,975` cents (`$199.75 USD`); revised budget `25,000,000 + 19,975 = 25,019,975` cents (`$250,199.75 USD`); net delay `3` calendar days; revised finish `2026-02-03`. Shared budget widths: baseline `25,000,000 / 25,019,975 × 100 = 99.9202%`; revised `100%`. | Direct function calls returned `totalCents: 19975`, `revisedBudgetCents: 25019975`, `floatUsedDays: 5`, `netDelayDays: 3`, and `revisedFinishDate: 2026-02-03`. Summary showed the supplied change name, `$250,000.00 USD` baseline, `$199.75 USD` increase, `$250,199.75 USD` revised budget, `2026-01-31` planned and `2026-02-03` revised finish. Cost bars were `99.9202%`/`100%`; material/labor widths were `62.8285%`/`37.1715%`; float assumption was present. | **PASS** |
| `spec.md` V5 small-value case; baseline `$0.00 USD`; materials `$0.10 USD`; labor `$0.20 USD`; planned finish `2026-03-01`; requested delay/float `0/0` calendar days. | Increase and revised budget `$0.30 USD`; materials/labor widths `33.3333%`/`66.6667%`; unchanged finish. | Direct `calculateCost` returned `totalCents: 30` and `revisedBudgetCents: 30`. Summary showed `$0.30 USD` increase and revised budget; material/labor labels and widths matched; baseline/revised budget bars were `0%`/`100%`; revised finish remained `2026-03-01`. | **PASS** |
| `spec.md` V5 zero boundary; baseline, materials, and labor all `$0.00 USD`; planned finish `2026-03-01`; requested delay/float `0/0` calendar days. | Increase and revised budget `$0.00 USD`; all cost bars `0%`; unchanged finish. | Direct `calculateCost` returned `totalCents: 0` and `revisedBudgetCents: 0`. Summary showed `$0.00 USD` increase and revised budget; all component and budget bars were `0%`; revised finish remained `2026-03-01`. | **PASS** |
| Stage 5 V1-V3 regression; valid V1 case with change name `V1 sample`, zero baseline, materials `$125.50 USD`, labor `$74.25 USD`, planned finish `2026-01-31`, requested delay/float `8/5` calendar days. | Increase `$199.75 USD`, material/labor widths `62.8285%`/`37.1715%`, net delay `3` calendar days, revised finish `2026-02-03`. | Browser results matched all expected values and widths. | **PASS** |
| Stage 5 V2 regression; planned finish `2026-01-31`, delay/float pairs `3/5`, `5/5`, and `8/5` calendar days. | Net delays `0`, `0`, and `3` calendar days; coincident markers at `50%`/`50%` for the first two; `0%`/`100%` for the last. | Observed net delays and marker positions matched; coincidence status was visible only for the first two. | **PASS** |
| Stage 5 V3 regression; submit all seven required fields blank. | Seven field-specific errors, no estimate, print action disabled. | Seven inputs had `aria-invalid="true"`; results remained hidden and print action remained disabled. | **PASS** |
| After a valid estimate, change material to `1.001` USD and submit; then separately change baseline to `-1` USD and submit, keeping schedule values valid. | Reject invalid money inputs; clear cost and owner-summary sections that depend on cost/baseline; retain valid schedule results; disable printing. | Both invalid values showed field errors. Cost and owner-summary sections hid, valid schedule results stayed visible, and print was disabled. | **PASS** |
| `spec.md` V6; valid V4 summary in emulated print media. Then invalidate the baseline and check print media again. | Valid summary only: form hidden, summary/cost/timeline visible; invalid input must not expose stale printable results. | With valid V4, print media matched, `body.print-ready` was set, `#results`, owner summary, cost visual, and schedule timeline computed visible, and the form computed hidden. After baseline became invalid, `print-ready` was false, the print button was disabled, and results computed hidden in print media. Print text contained the same exact amounts, dates, duration labels, timeline, and float assumption as the screen. | **PASS: print-media behavior. Actual print preview/page output Unverified.** |
| Reset after an estimate. | Clear all seven fields and results; disable printing. | All fields were empty, results hidden, and print disabled. | **PASS** |
| Narrow-screen regression at `390 × 844` and `320 × 740` CSS pixels with a valid estimate. | No horizontal overflow; estimate remains visible. | At both widths document scroll width equaled viewport width; results remained visible. | **PASS** |

### Failure and retest record

| Run | Actual outcome | Status |
|---|---|---|
| First V6 print-media inspection queried the print button by accessible role after the print stylesheet hid the form. The locator timed out because the hidden button is excluded from the accessible role query. | Test-selector mismatch; no application defect indicated. | **Initial assertion failed (test selector)** |
| Retest queried the button by its stable `#print-summary` selector and rechecked valid and invalid print states. | Valid summary was printable; invalid baseline disabled printing and hid all results in print media. | **PASS** |
| Attempted `page.pdf({ format: "Letter" })` to inspect pagination. The integrated browser returned `Page.printToPDF wasn't found`. | Could not produce a PDF or directly inspect page count/clipping/grayscale output; the CSS print-media visibility checks remained available. | **Unverified; no PDF retest possible in this browser** |

### Current-form reproduction steps

1. Open the root [`index.html`](../index.html) directly in a browser.
2. For V4, enter change name `Lobby finish revision`, baseline `250000.00`, material `125.50`, labor `74.25`, planned finish `2026-01-31`, requested delay `8`, and available float `5`; select **Calculate impact**. Compare exact budget values, cost-bar widths, `3` calendar days net, and revised finish `2026-02-03`.
3. Use V5 small values: baseline `0.00`, material `0.10`, labor `0.20`, planned finish `2026-03-01`, and delay/float `0/0`; confirm `$0.30 USD`, proportions, and unchanged finish. Repeat with material and labor `0.00`; confirm zero values and zero-width bars.
4. For invalid-after-valid behavior, first calculate V4. Edit material to `1.001` or baseline to `-1` and submit; confirm cost and summary clear, schedule remains visible, and printing is disabled.
5. To inspect print styles, calculate valid V4, emulate print media, and dispatch `beforeprint`; confirm only the complete result is visible. Invalidate baseline and repeat; confirm no printable results appear. Actual print preview remains unverified.
6. Repeat a valid estimate at `390 × 844` and `320 × 740` CSS pixels; confirm no horizontal scrolling.

## Stage 6 comparison and regression validation

The provisional Stage 6 fixtures are synthetic and come from [`spec.md`](../spec.md), cases V7-V9; explicit User 1/User 2 approval remains pending. The app was opened as a fresh local `file://` page and exercised in Chromium. Currency values are USD; durations are calendar days.

| Source and inputs | Independent expected result | Observed result | Status |
|---|---|---|---|
| V7 Load Demo; shared baseline `$50,000.00 USD`, planned finish `2026-12-18`; A materials `$1,200.50 USD`, labor `$799.50 USD`, requested delay/float `5/2`; B materials `$1,900.00 USD`, labor `$850.00 USD`, requested delay/float `2/2`. | A increase `120050 + 79950 = 200000` cents (`$2,000.00 USD`), revised budget `$52,000.00 USD` (`4.00%` above baseline), net delay `3` calendar days, finish `2026-12-21`. B increase `190000 + 85000 = 275000` cents (`$2,750.00 USD`), revised budget `$52,750.00 USD` (`5.50%` above baseline), net delay `0`, finish `2026-12-18`. A adds `$750.00 USD` less; B finishes `3` days earlier. | Load Demo filled A float as `2` calendar days, B float as `2`, and all other V7 inputs. The summary showed A at `$2,000.00 USD` and `2026-12-21`, B at `$2,750.00 USD` and `2026-12-18`; comparison reported A lower by `$750.00 USD` and B earlier by `3` calendar days. | **PASS** |
| V7 shared-scale visuals at Load Demo state. | Direct-cost maximum `$2,750.00 USD`; A total `72.7273%`, B `100%`. Budget maximum `$52,750.00 USD`; baseline `94.7867%`, A revised `98.5782%`, B revised `100%`. Shared timeline: planned markers at `0%`, A revised at `100%`, B revised at `0%`. | Direct-cost label was `$2,750.00 USD`; segment widths were A materials/labor `43.6545%`/`29.0727%` and B `69.0909%`/`30.9091%`. Budget widths were `94.7867%`, `98.5782%`, and `100%`. Markers represented the `3`-day shared scale and A/B dates; exact amounts and dates were labeled. The single-option cost chart was hidden in comparison mode. | **PASS** |
| Step 7 live edit; change A float from `2` to `5` calendar days and recalculate. | A net delay changes from `3` to `0` days, moving A's finish from `2026-12-21` to `2026-12-18`. B remains at `2026-12-18`. Both options then tie on finish date; A's cost remains `$2,000.00 USD`, B's `$2,750.00 USD`, and A remains `$750.00 USD` lower. | Changing A float to `5` and selecting **Calculate impact** updated A's finish to `2026-12-18`; B remained on `2026-12-18`. The finish comparison reported a tie at `0` calendar days, and the cost comparison still reported A adds `$750.00 USD` less. The four markers overlapped at `50%`. | **PASS** |
| V9 swapped pair; use the original non-tie pair (A float `2`, B float `2`) and then swap every option-specific input. | Before swapping, A costs `$750.00 USD` less and B finishes `3` days earlier. After swapping, B costs `$750.00 USD` less and A finishes `3` days earlier. Difference magnitudes remain `$750.00 USD` and `3` days. | Before swap, A was the cost winner and B finished earlier by `3` calendar days. After swap, B was the cost winner and A finished earlier by `3` calendar days. Exact difference magnitudes were unchanged. | **PASS** |
| V8 identical options; both options use A's V7 amounts and delay/float `5/2`. | Cost difference `$0.00 USD` and finish difference `0` calendar days; both finish `2026-12-21`, with each dimension explicitly tied and no overall winner. | UI reported a cost tie of `$0.00 USD` and finish-date tie of `0` calendar days, without assigning an overall winner. | **PASS** |
| V8 partial B; valid A, with only B materials filled (`$1,900.00 USD`) and the other B-specific fields blank. | Show B field errors, retain valid A summary/cost/schedule, hide B comparison, and withhold printing. Disabling B clears B fields and restores printable A-only output. | Three B fields were marked invalid. A summary, cost, and schedule remained visible; comparison hid; print was disabled; print-media results were hidden and `print-ready` was false. Unchecking B cleared all four B fields and enabled A-only printing. | **PASS** |
| Full Clear after a valid two-option demo. | Clear shared and option fields, disable B, hide results, and disable printing. | All shared, A, and B inputs were empty; B was disabled; results were hidden and printing disabled. | **PASS** |
| Two-option print-media behavior with valid V7. | Print both complete options, shared scales, dates, and differences; hide form controls. | `beforeprint` set `print-ready`, hid the form, kept the comparison visible, and the print result included the `$750.00 USD` difference. | **PASS: print-media behavior; actual preview remains Unverified.** |
| V1-V3 and V4-V6 regression. | Preserve prior cost, schedule, invalid-input, owner-summary, and print-gating results. | V1 showed `$199.75 USD`, component widths `62.8285%`/`37.1715%`, net delay `3` days, and finish `2026-02-03`. V2 delay/float pairs `3/5`, `5/5`, `8/5` returned `0`, `0`, `3` days, with marker pairs `50%/50%`, `50%/50%`, `0%/100%`. V3 blank submit showed seven errors; invalid material hid cost/summary but retained schedule, and invalid delay hid schedule but retained cost. V4 returned `$199.75 USD` increase, `$250,199.75 USD` revised budget, and budget widths `99.9202%`/`100%`. V5 showed `$0.30 USD` with `33.3333%`/`66.6667%` cost widths, then `$0.00 USD` and all-zero widths. V6 print-media check showed a valid summary and hid the form; invalid baseline removed `print-ready` and hid results. | **PASS** |
| Laptop and phone layout; valid V7 at `1366 × 900`, `390 × 844`, and `320 × 740` CSS pixels. | No horizontal overflow; shared comparison results remain visible. | At all three viewports document scroll width equaled viewport width; comparison results remained visible. No browser console or page errors were captured. | **PASS** |

### Stage 6 reproduction steps

1. Open the root [`index.html`](../index.html) directly in a fresh browser page and select **Load Demo**. Confirm Option A float starts at `2` calendar days; A finishes `2026-12-21`, B finishes `2026-12-18`, A adds `$750.00 USD` less, and the shared chart scales match V7.
2. Change Option A float from `2` to `5` calendar days and select **Calculate impact**. Confirm both revised finishes are `2026-12-18`, A remains `$750.00 USD` lower, and all four timeline markers coincide.
3. Use the original non-tie pair from V9, then swap all A/B material, labor, delay, and float inputs. Confirm the cost and schedule winners reverse and the differences stay `$750.00 USD` and `3` calendar days.
4. Make A and B identical; confirm both tie labels and no overall winner. Then leave only B's material field filled; confirm B errors, retained A results, hidden comparison, and disabled print. Disable B and confirm A-only print returns.
5. Load the demo again and use **Clear**. Confirm all shared and option fields clear, Option B disables, results disappear, and print disables.
6. With valid V7 data, emulate print media and dispatch `beforeprint`; confirm the form is hidden and both-option comparison is present. Repeat with partial B and confirm no printable results appear.
7. Repeat V1-V6 cases in the table above. At `1366 × 900`, `390 × 844`, and `320 × 740` CSS pixels, confirm there is no horizontal overflow.

### Stage 6 unverified items

- User 1/User 2 approval of the Stage 6 cost scales and schedule comparison remains pending; these browser runs do not constitute owner approval.
- Stage 5 V6 actual print-preview pagination, clipping, and grayscale output remain unverified; the browser could emulate print media but could not generate a PDF.
- Public deployment behavior remains unverified. No deployed URL was supplied; the expected GitHub Pages URL in the README previously returned 404. Local browser verification does not establish deployed behavior.
