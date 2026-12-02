# User 2 Schedule Validation: V2, V3, and Stage 3

## Result summary

| Area | Status | Evidence |
|---|---|---|
| V2 float boundaries | PASS | Requested delay below, equal to, and above float returned 0, 0, and 3 net calendar days. |
| V3 date/day validation | PASS | Impossible dates, unsupported year `0000`, blank days, negative days, and fractional days returned structured errors. |
| Calendar arithmetic | PASS | Leap-day and year-rollover results matched independent hand counts. |
| Float monotonicity | PASS | Checked all 961 combinations of requested delay `0–30` and float `0–30` calendar days. More float never increased net delay or revised finish date. |
| Timeline consistency | PASS | Rendered date text and `<time datetime>` values matched calculation output; marker order matched ISO date order; coincident dates placed both markers at `50%` and showed the note. |
| User 3 integration copy | CORRECTED | Three copy inconsistencies found in review were corrected and rechecked in Chrome. |

## Sources and independent method

- The V2 formula and Stage 3 contract are specified in [`spec.md`](../spec.md): `floatUsedDays = min(requestedDelayDays, availableFloatDays)`, `netDelayDays = requestedDelayDays - floatUsedDays`, and revised finish = planned finish plus net calendar days.
- Gregorian leap-year rule: [U.S. Naval Observatory, “Leap Years”](https://aa.usno.navy.mil/faq/leap_years). A year divisible by `4` is a leap year except century years not divisible by `400`.
- The hand counts below use calendar-date counting: the next date after a planned finish is day `1`; no time-of-day, time-zone, or workday adjustment is applied.
- Fixtures are synthetic. Expected values were calculated independently from the formula and calendar rule, then compared with the browser output.

## Hand counts, expected values, observed values

| Case | Inputs | Independent hand count and expected value | Observed value | Status |
|---|---|---|---|---|
| V2 below float / coincident dates | Planned `2026-06-15`; requested delay `3` calendar days; float `5` calendar days. | Float used = `min(3,5) = 3`; net = `3-3 = 0`; revised date = `2026-06-15`. | Float used `3`; net days `0`; revised date `2026-06-15`; both markers at `50%`; coincident-date note visible. | PASS |
| V2 equal to float / exact float | Planned `2026-06-15`; requested delay `5` calendar days; float `5` calendar days. | Float used = `min(5,5) = 5`; net = `5-5 = 0`; revised date = `2026-06-15`. | Float used `5`; net days `0`; revised date `2026-06-15`; both markers at `50%`; coincident-date note visible. | PASS |
| V2 above float | Planned `2026-01-31`; requested delay `8` calendar days; float `5` calendar days. | Float used = `min(8,5) = 5`; net = `8-5 = 3`. Count forward: Feb `1`, Feb `2`, Feb `3`; revised date = `2026-02-03`. | Float used `5`; net days `3`; revised date and timeline label `2026-02-03`; planned marker `0%`, revised marker `100%`. | PASS |
| Zero delay | Planned `2026-06-15`; requested delay `0`; float `0` calendar days. | Float used `0`; net = `0-0 = 0`; revised date remains `2026-06-15`. | Float used `0`; net days `0`; revised date `2026-06-15`; coincident markers and note. | PASS |
| Impossible date | Planned date `2025-02-29`. | 2025 is not a leap year, so February has `28` days; the input must be rejected. | `validateCalendarDate` returned `ok: false`; no result/timeline was rendered for invalid form data. | PASS |
| Leap date validation | Planned date `2024-02-29`. | 2024 is divisible by `4` and is not a non-leap century year; February `29` is valid. | `validateCalendarDate` returned `ok: true`. | PASS |
| Fractional / negative / blank day counts | Requested days `1.5`, `-1`, and blank. | Calendar-day counts must be non-negative whole numbers; all three inputs are invalid. | `validateCalendarDays` returned `ok: false` for each value. | PASS |
| Leap-day addition | `2024-02-28 + 1` day; then `2024-02-29 + 1` day. | The first count lands on `2024-02-29`; the second lands on `2024-03-01`. | `addCalendarDays` returned `2024-02-29` and `2024-03-01`. | PASS |
| Year rollover | `2025-12-31 + 1` day. | The next calendar date is `2026-01-01`. | `addCalendarDays` returned `2026-01-01`. | PASS |
| Float monotonicity | Each requested delay from `0` through `30`; each available float from `0` through `30` calendar days. | For fixed requested delay `D`, `max(0,D-F)` cannot increase as float `F` increases. | All `961` combinations passed; each increase in float kept or reduced net delay and revised finish date. | PASS |
| Timeline/result consistency | Planned `2026-01-31`; requested `8`; float `5`. | Numeric result is net `3` and revised date `2026-02-03`; planned date precedes revised date. | Visible planned/revised text and machine-readable date values matched the returned object; planned marker was at `0%`, revised at `100%`. | PASS |

The browser run also checked the User 1 cost result and V3 empty, success, invalid-submit, and stale-result-clearing states because they share the integrated form. All those checks passed. They do not alter the schedule hand counts above.

## User 3 integration review and feedback

I reviewed the integrated `index.html` before the copy fix. These User 3-owned strings were stale or inconsistent with the added schedule date and timeline:

1. The empty state at `index.html` says, “Enter all four values,” but there are now five required fields, including planned finish date.
2. The scope note says the app “does not calculate … a revised finish date,” while the schedule calculation returns and displays `revisedFinishDate` and the timeline includes a revised finish marker.
3. The method note describes net impact as requested delay minus available float. This gives the right net value with a zero minimum, but it does not explain the rendered “Float used” value. The integrated explanation should state that float used is the smaller of requested delay and available float, net days are requested delay minus float used, and the revised date adds net days to the planned date.

**Feedback for User 3:** update the empty-state field count, remove the revised-finish-date exclusion from the scope note, and align the method note with the Stage 3 formula and visible timeline labels. This feedback was applied to the three messages in `index.html`. I did not send a separate message to User 3.

### Copy-fix verification

The messages now say that all five values are required; the scope note excludes taxes, markup, full critical-path impacts, and owner approval while allowing revised finish-date calculation; and the method note explains float used, net days added, and the revised finish-date formula. Headless Chrome confirmed all three messages and a valid rendered result at `390×844 px` and `1280×900 px`; five assertions passed at each viewport, with no horizontal overflow.

## Reproduction steps

1. Open the root `index.html` directly in Chrome.
2. Open Developer Tools and select the Console.
3. Run the following schedule cases and compare the returned fields with the table above:

```js
const below = calculateScheduleImpact({
  plannedFinishDate: "2026-06-15",
  requestedDelayDays: 3,
  availableFloatDays: 5
});
const exact = calculateScheduleImpact({
  plannedFinishDate: "2026-06-15",
  requestedDelayDays: 5,
  availableFloatDays: 5
});
const above = calculateScheduleImpact({
  plannedFinishDate: "2026-01-31",
  requestedDelayDays: 8,
  availableFloatDays: 5
});
console.assert(below.netDelayDays === 0 && below.revisedFinishDate === "2026-06-15");
console.assert(exact.floatUsedDays === 5 && exact.netDelayDays === 0);
console.assert(above.floatUsedDays === 5 && above.netDelayDays === 3);
console.assert(above.revisedFinishDate === "2026-02-03");
console.assert(!validateCalendarDate("2025-02-29").ok);
console.assert(validateCalendarDate("2024-02-29").ok);
console.assert(!validateCalendarDays(1.5, "Requested delay").ok);
console.assert(!validateCalendarDays(-1, "Requested delay").ok);
console.assert(addCalendarDays("2024-02-28", 1).value === "2024-02-29");
console.assert(addCalendarDays("2025-12-31", 1).value === "2026-01-01");
```

4. Verify monotonicity with this property check:

```js
for (let requested = 0; requested <= 30; requested++) {
  let previous = Infinity;
  for (let floatDays = 0; floatDays <= 30; floatDays++) {
    const result = calculateScheduleImpact({
      plannedFinishDate: "2025-12-15",
      requestedDelayDays: requested,
      availableFloatDays: floatDays
    });
    console.assert(result.netDelayDays <= previous);
    previous = result.netDelayDays;
  }
}
```

5. Call `renderScheduleTimeline(above)`. Confirm the planned and revised text and each `<time>` element's `dateTime` match `above.plannedFinishDate` and `above.revisedFinishDate`; the planned marker should precede the revised marker. Call `renderScheduleTimeline(below)` and confirm both markers are at `50%` with the coincident-date note visible.
6. Submit the integrated form with valid inputs, then edit a value and submit an invalid fractional/negative day count. Confirm the current estimate clears and no invalid estimate remains visible.

## Browser verification record

- Browser: headless Google Chrome.
- Stage 3 focused run: `10` checks passed, including all invalid/date boundaries, leap day, year rollover, coincident timeline state, marker/date consistency, and the `961`-combination float monotonicity check.
- V2 and responsive run: six assertions passed at each viewport `390×844 px` and `1280×900 px`, including below/equal/above float and no horizontal overflow with the timeline visible.
- Earlier integrated run: `13` assertions passed for schedule behavior, cost arithmetic, form rendering, empty/error/stale states, and narrow viewport.
- Temporary verification HTML was removed after each run; only this report and the User 2 prompt log are intended repository changes.
