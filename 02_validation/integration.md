# Integrated App Validation: V1-V3

## Scope and sources

These are browser checks of the merged root `index.html`, using the synthetic inputs and independent hand calculations in [`spec.md`](../spec.md). Cost expectations use the approved integer-cent formula and chart contract recorded in [`cost.md`](./cost.md); schedule expectations use the float/date formula and timeline contract in [`schedule.md`](./schedule.md). The fixtures are synthetic and are not project estimates.

The app was opened directly from the workspace in the shared browser. Standard runs used a `1280 × 900` CSS-pixel viewport; narrow-screen runs used `390 × 844` and `320 × 740` CSS pixels. No browser runtime errors occurred.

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
- Stage 5 nonzero baseline-budget input, complete owner summary, and print-preview cases V4-V6.
