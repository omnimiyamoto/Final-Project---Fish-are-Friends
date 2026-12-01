# User 1 Cost Validation

## Source

- Approved V1 formula: direct cost equals material cents plus labor cents.
- Approved V3 behavior: blank and invalid USD precision return field errors and no estimate.
- Stage 2 source: `index.html`, functions `validateCostInputs`, `calculateCost`, and `renderCostVisual`.
- Baseline: $0.00 USD (0 cents).
- All arithmetic is compared in integer cents.

## Reproduction steps

1. Open `index.html` directly in a browser.
2. Enter the listed material and labor USD values.
3. Enter valid schedule values if the full form is used, such as 8 requested calendar days and 5 available float calendar days.
4. Select Calculate.
5. Compare the Direct cost increase, exact materials/labor amounts, stacked bar, and revised budget amount.
6. For function-only checks, open the browser console and call `validateCostInputs(...)`, `calculateCost(...)`, and `renderCostVisual(...)`.

## V1 and V3 cost cases

| Case | Source and inputs | Hand calculation | Expected | Observed | Status |
|---|---|---|---|---:|---|
| V1 zero baseline and zero cost | `validateCostInputs("0", "0")`; baseline 0 cents | `0 + 0 = 0` cents; revised `0 + 0 = 0` cents | `$0.00 USD`; increase 0 cents; revised 0 cents | Not executed in a browser or test runtime | **Unverified** |
| V1/V3 $125.50 + $74.25 | Material 12550 cents; labor 7425 cents; baseline 0 cents | `12550 + 7425 = 19975` cents | `$199.75 USD`; revised `19975 - 0 = 19975` cents | Independent Python arithmetic returned 19975 cents; browser execution was not run | **Arithmetic passed; runtime unverified** |
| Zero baseline | Material 300 cents; labor 200 cents; baseline 0 cents | `300 + 200 = 500` cents; revised `0 + 500 = 500` cents | `$5.00 USD`; revised `$5.00 USD` | Not executed in a browser or test runtime | **Unverified** |
| Small increase $0.10 + $0.20 | Material 10 cents; labor 20 cents; baseline 0 cents | `10 + 20 = 30` cents | `$0.30 USD`; not collapsed to zero | Independent Python arithmetic returned 30 cents; browser execution was not run | **Arithmetic passed; runtime unverified** |
| Blank input | Material `""`; labor `""` | No cents conversion | `{ ok: false }` for each; field REQUIRED errors; no estimate | Source contains blank check and REQUIRED result; browser execution was not run | **Source passed; runtime unverified** |
| Invalid precision | Material `1.001`; labor `0` | More than two decimal places rejects parsing | Material INVALID_MONEY_FORMAT field error; no estimate | Source contains the two-decimal regex and INVALID_MONEY_FORMAT result; browser execution was not run | **Source passed; runtime unverified** |

## Required properties

| Property | Inputs | Hand calculation | Expected | Observed | Status |
|---|---|---|---|---|---|
| Revised minus baseline | Material 12550 cents; labor 7425 cents; baseline 500 cents | Increase `12550 + 7425 = 19975` cents; revised `500 + 19975 = 20475` cents; revised-minus-baseline `20475 - 500 = 19975` cents | Revised-minus-baseline must equal the 19975-cent increase | Independent Python arithmetic returned 19975 cents; source performs baseline plus total | **Arithmetic/source passed; runtime unverified** |
| $1 material increase | Base material 100 cents, labor 200 cents; changed material 200 cents, labor 200 cents | Base increase 300 cents; changed increase 400 cents; baseline 500 cents so revised 800 and 900 cents | Increase changes by 100 cents and revised changes by 100 cents | Independent Python arithmetic returned `(100, 100)` cent deltas; source uses material cents directly | **Arithmetic/source passed; runtime unverified** |

## Chart consistency

`renderCostVisual(cost)` takes the same `cost` object returned by `calculateCost`. It renders material and labor exact amounts from `cost.materialCostCents` and `cost.laborCostCents`, the revised amount from `cost.revisedBudgetCents`, and the owner increase from `cost.totalCents`.

The stacked-bar widths are material cents divided by total cents and labor cents divided by total cents. Zero totals set both widths to 0%. Baseline and revised budget displays use 0 and `revisedBudgetCents`; a zero revised amount is also rendered at 0%.

Python source checks found `material-cost-amount`, `labor-cost-amount`, `baseline-budget-amount`, `revised-budget-amount`, `owner-cost-summary`, `calculateCost`, `validateCostInputs`, and `renderCostVisual`. Independent arithmetic passed.

Runtime chart consistency is **Unverified** because Node.js and direct-browser execution were unavailable or not run.

## User 2 schedule review

Static review of `calculateScheduleImpact` and V2 hand cases:

| Case | Expected net delay | Static implementation | Feedback |
|---|---:|---:|---|
| Requested 3, float 5 | `max(0, 3 - 5) = 0` calendar days | `Math.max(0, requested - float)` | Passes the formula |
| Requested 5, float 5 | `max(0, 5 - 5) = 0` calendar days | `Math.max(0, requested - float)` | Passes the formula |
| Requested 8, float 5 | `max(0, 8 - 5) = 3` calendar days | `Math.max(0, requested - float)` | Passes the formula |

Actual feedback: the schedule function is statically consistent with V2/V3. It rejects negative, fractional, blank, and unsafe non-integer calendar-day values. Browser/runtime confirmation remains unverified.
