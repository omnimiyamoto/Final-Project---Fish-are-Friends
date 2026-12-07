# User 1 Cost Validation

## Source

- Approved V1 formula: direct cost equals material cents plus labor cents.
- Approved schedule-cost behavior: schedule delay cost equals net delay days after float multiplied by the entered USD-per-calendar-day rate.
- Revised budget includes direct cost plus schedule delay cost (and the baseline budget where provided).
- Approved V3 behavior: blank and invalid USD precision return field errors and no estimate.
- Stage 2 source: `index.html`, functions `validateCostInputs`, `calculateCost`, and `renderCostVisual`.
- Baseline: $0.00 USD (0 cents).
- All arithmetic is compared in integer cents.

## Reproduction steps

1. Open `index.html` directly in a browser.
2. Enter a valid project planned finish date.
3. Enter the listed material, labor, and cost-per-net-delay-day USD values for each change order.
4. Enter valid schedule values for each row, such as 8 requested calendar days and 5 available float calendar days.
5. Select Calculate change orders.
6. Compare each row's direct cost increase, net schedule delay, schedule delay cost, total increase, and revised finish date, then check the summed costs, individual net-delay days, component amounts, stacked bar, and revised amount.
7. For function-only checks, open the browser console and call `validateCostInputs(...)`, `calculateCost(...)`, `calculateScheduleImpact(...)`, and `renderCostVisual(...)`.

## V1 and V3 cost cases

| Case | Source and inputs | Hand calculation | Expected | Observed | Status |
|---|---|---|---|---:|---|
| V1 zero baseline and zero cost | All costs `0`; requested/float `0/0`; baseline 0 cents | `0 + 0 + 0 = 0` cents; revised `0 + 0 = 0` cents | `$0.00 USD`; increase 0 cents; revised 0 cents | Browser form showed zero direct/schedule/total/revised amounts and zero-width bars | **Passed in browser** |
| V1/V3 $125.50 + $74.25 | Material 12550 cents; labor 7425 cents; rate 25000 cents/day; requested/float `8/5`; baseline 0 cents | Direct cost `12550 + 7425 = 19975` cents | Direct cost `$199.75 USD`; browser also showed `$750.00 USD` schedule cost and `$949.75 USD` total increase | Browser form showed exact expected direct amount and the schedule-cost extension outputs | **Passed in browser** |
| Zero baseline | Material 300 cents; labor 200 cents; baseline 0 cents | `300 + 200 = 500` cents; revised `0 + 500 = 500` cents | `$5.00 USD`; revised `$5.00 USD` | Not executed in a browser or test runtime | **Unverified** |
| Small increase $0.10 + $0.20 | Material 10 cents; labor 20 cents; rate $250/day; requested/float `3/5`; baseline 0 cents | `10 + 20 + 0 = 30` cents | `$0.30 USD`; not collapsed to zero | Browser form showed `$0.30 USD` total and `$0.00 USD` schedule cost | **Passed in browser** |
| Blank delay rate | Delay rate `""`; other inputs valid | No cents conversion | Field REQUIRED error and no estimate | Browser showed “Enter cost per net delay day in USD.” and hid results | **Passed in browser** |
| Invalid delay-rate precision | Delay rate `1.001` USD/day; other inputs valid | More than two decimal places rejects parsing | Delay-rate INVALID_MONEY_FORMAT field error and no estimate | Browser showed the precision error and hid results | **Passed in browser** |

## Required properties

| Property | Inputs | Hand calculation | Expected | Observed | Status |
|---|---|---|---|---|---|
| Revised minus baseline | Material 12550 cents; labor 7425 cents; baseline 500 cents | Increase `12550 + 7425 = 19975` cents; revised `500 + 19975 = 20475` cents; revised-minus-baseline `20475 - 500 = 19975` cents | Revised-minus-baseline must equal the 19975-cent increase | Independent Python arithmetic returned 19975 cents; source performs baseline plus total | **Arithmetic/source passed; runtime unverified** |
| $1 material increase | Base material 100 cents, labor 200 cents; changed material 200 cents, labor 200 cents | Base increase 300 cents; changed increase 400 cents; baseline 500 cents so revised 800 and 900 cents | Increase changes by 100 cents and revised changes by 100 cents | Independent Python arithmetic returned `(100, 100)` cent deltas; source uses material cents directly | **Arithmetic/source passed; runtime unverified** |

## Chart consistency

`renderCostVisual(cost)` takes the same `cost` object returned by `calculateCost`. It renders exact material, labor, and schedule amounts from their respective result fields, the revised amount from `cost.revisedBudgetCents`, and the direct and total increases from `cost.totalCents` and `cost.totalCostIncreaseCents`.

The stacked-bar widths are each component divided by `totalCostIncreaseCents`. Zero totals set all widths to 0%. Baseline and revised budget displays use 0 and `revisedBudgetCents`; a zero revised amount is also rendered at 0%.

Browser execution confirmed the breakdown includes materials, labor, and schedule delay, the sum of component bar widths is approximately 100%, and the owner summary reports the rate and net days. The calculator and results fit within a 375-pixel viewport.

The full page still has horizontal overflow at that viewport because the pre-existing static mockup badge extends beyond the viewport; it is outside this cost feature and was not changed.

## User 2 schedule review

Static review of `calculateScheduleImpact` and V2 hand cases:

| Case | Expected net delay | Static implementation | Feedback |
|---|---:|---:|---|
| Requested 3, float 5 | `max(0, 3 - 5) = 0` calendar days | `Math.max(0, requested - float)` | Passes the formula |
| Requested 5, float 5 | `max(0, 5 - 5) = 0` calendar days | `Math.max(0, requested - float)` | Passes the formula |
| Requested 8, float 5 | `max(0, 8 - 5) = 3` calendar days | `Math.max(0, requested - float)` | Passes the formula |

Actual feedback: browser checks confirmed the schedule function returns 0, 0, and 3 net days for requested/float cases 3/5, 5/5, and 8/5.

## Schedule delay cost cases

| Case | Inputs | Hand calculation | Expected | Status |
|---|---|---|---|---|
| Delay beyond float | Material 12550 cents; labor 7425 cents; baseline 25000000 cents; rate 25000 cents/day; requested/float 8/5 days | Net delay `max(0, 8 - 5) = 3`; schedule cost `3 * 25000 = 75000` cents; direct cost `12550 + 7425 = 19975` cents; total increase `19975 + 75000 = 94975` cents; revised `25000000 + 94975 = 25094975` cents | Schedule cost `$750.00 USD`; total increase `$949.75 USD`; revised budget `$250,949.75 USD` | Browser form showed direct `$199.75`, schedule `$750.00`, total/revised `$949.75`; pure function returned revised 25094975 cents with baseline | **Passed in browser** |
| Delay fully absorbed by float | Rate 25000 cents/day; requested/float 5/5 days | Net delay `max(0, 5 - 5) = 0`; schedule cost `0 * 25000 = 0` cents | No schedule cost; direct cost still included | `calculateScheduleImpact` returned 0 net days; cost function returned 0 schedule cents | **Passed in browser** |
| Delay within float | Rate 25000 cents/day; requested/float 3/5 days | Net delay `max(0, 3 - 5) = 0`; schedule cost `0 * 25000 = 0` cents | No schedule cost; direct cost still included | Browser form showed 0 net days and `$0.00` schedule cost | **Passed in browser** |
| Invalid delay rate | Delay rate `1.001` USD/day or blank in the form | More than two decimal places is invalid; blank is required | Field-specific error and no estimate | Browser verified both precision and blank-rate errors with results hidden | **Passed in browser** |
| Schedule-cost overflow | Net delay 2 days; delay rate `Number.MAX_SAFE_INTEGER` cents/day | Product is greater than `Number.MAX_SAFE_INTEGER` | Structured `SCHEDULE_COST_OUT_OF_RANGE` error; no unsafe revised budget | Browser pure-function call returned the expected error code and field | **Passed in browser** |

These cases were executed in the browser against the integrated form and pure functions. The print-preview case V6 remains unverified because print-ready owner-summary behavior is not implemented.

## Multiple change-order cases

| Case | Inputs | Independent expected result | Observed | Status |
|---|---|---|---|---|
| Two change orders and sum | Planned finish `2026-01-31`. CO1: material/labor USD `125.50/74.25`, rate USD `250/day`, requested/float `8/5`. CO2: material/labor USD `1.00/2.00`, rate USD `100/day`, requested/float `5/5`. | CO1 direct `$199.75`, schedule `$750.00`, total `$949.75`, net 3 days, individual revised finish `2026-02-03`. CO2 direct `$3.00`, schedule `$0.00`, total `$3.00`, net 0 days, individual revised finish `2026-01-31`. Sum direct `$202.75`, schedule `$750.00`, total/revised `$952.75`, individual net days 3; no combined revised finish. | Browser displayed both per-order results and revised dates, exact aggregate values, and no combined revised date. | **Passed in browser** |
| Add/remove/clear entries | Open calculator, add a row, remove a row, and select Clear all. | One blank row is present initially; entries are dynamically added/removed; Clear all leaves one blank entry. | Browser confirmed one row on reload, two after add, and one blank row after clear; single-row remove is disabled. | **Passed in browser** |
| Invalid row clears previous results | Add an empty row and submit after a valid summary. | Field-level errors appear and all per-order and aggregate results are hidden. | Browser showed errors on each invalid row and hid all results. | **Passed in browser** |
| Phone-width multi-order layout | Two valid rows and summary at 375px viewport width. | Change-order cards and aggregate summary fit the viewport. | Earlier browser checks confirmed rows and summary fit; current date-integration check confirmed the calculator card and results fit. The overall document remains wider from the pre-existing static mockup badge. | **Calculator layout passed; full-page overflow remains** |
| Aggregate overflow | Two change orders each with material cost `Number.MAX_SAFE_INTEGER` cents. | The combined sum exceeds the safe integer range; no estimate is shown. | Browser displayed the explicit supported-range form error and hid all results. | **Passed in browser** |

## Planned-finish date integration

| Case | Inputs | Expected result | Observed | Status |
|---|---|---|---|---|
| Missing planned date | Blank project planned finish date; submit the initial blank order. | Date-specific validation error; no per-order or aggregate results. | Browser marked the date field invalid and kept results hidden. | **Passed in browser** |
| Leap-day arithmetic | Planned finish `2024-02-28`; requested/float `1/0`; all costs zero. | One net calendar day; revised finish `2024-02-29`; zero cost remains `$0.00 USD`. | Browser displayed the expected revised date and zero cost; the calculator and result card fit at 375px. | **Passed in browser** |
| Independent dates for multiple orders | Planned finish `2026-01-31`; use the two-order inputs above. | Order 1 revised finish `2026-02-03`; Order 2 revised finish `2026-01-31`; no combined revised finish. | Browser displayed both individual timelines and dates; aggregate totals remained `$952.75 USD` with three summed individual net-delay days. | **Passed in browser** |
