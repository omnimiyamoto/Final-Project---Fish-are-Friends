# Construction Change Order Cost Calculator

A single-page calculator that helps a contractor prepare and explain the direct-cost and schedule effects of a proposed change. It reports the estimate for an owner to review; it does not approve or reject the change.

## Intended users

Contractors enter the change details and explain the estimate. Owners review the cost and schedule impact. The app labels units and explains how the cost and schedule results are calculated.

## What the app does

- Adds material and labor costs and shows the direct-cost total in USD.
- Accepts a planned finish date, requested delay, and available float in calendar days.
- Applies float to the requested delay, then shows float used, net days added, and the revised finish date.
- Shows planned and revised dates on a shared schedule timeline, including an explicit state when the dates coincide.
- Validates real calendar dates and non-negative whole calendar-day counts.

The current app displays a direct-cost total; it does not render separate cost bars. The screenshots below show the current total and schedule timeline.

## Open locally

Open the root [`index.html`](./index.html) directly in a modern browser, or double-click it in the file browser. No install, server, build step, or framework is required.

## Published URL

[Expected GitHub Pages URL](https://omnimiyamoto.github.io/Final-Project---Fish-are-Friends/)

The deployed URL and deployed phone flow are **Unverified**: this environment could not connect to the site. The local app was checked in Chrome mobile emulation at a `390`-pixel CSS viewport; the result and timeline fit without horizontal overflow.

## Example and demo portion

Example inputs:

- Material cost: `$125.50 USD`
- Labor cost: `$74.25 USD`
- Planned finish: `2026-01-31`
- Requested delay: `5 calendar days`
- Available float: `2 calendar days`

The direct-cost result is `$199.75 USD`. Float absorbs `2` of the requested `5 calendar days`, leaving `5 - 2 = 3 calendar days` of net delay. Add those `3 calendar days` to the planned finish: February `1` is day `1`, February `2` is day `2`, and February `3` is day `3`. The revised finish is `2026-02-03`.

**Demo script:** “The change requests five calendar days of additional work. The schedule has two calendar days of available float, which can absorb two of those days. Five requested days minus two days of float leaves three net days added. Starting from January 31, the revised finish date moves to February 3. The timeline shows both dates so the owner can see that shift.”

## Screenshots

These are full-page screenshots of the actual app with the example inputs above. The phone capture uses a `390`-pixel CSS viewport.

![Desktop app showing the direct-cost total and schedule timeline](03_output/calculator-desktop.png)

![Phone-sized app showing the direct-cost total and schedule timeline](03_output/calculator-phone.png)

## Reproduce validation

- [`spec.md`](./spec.md) records the V1 cost and schedule cases and the Stage 3 schedule contract.
- [`02_validation/schedule.md`](./02_validation/schedule.md) includes sources, hand counts, expected and observed values, browser results, and steps for date, delay, float, leap-day, rollover, timeline, and monotonicity checks.
- To independently check the schedule function, open `index.html`, open the browser developer console, and run:

```js
const result = calculateScheduleImpact({
  plannedFinishDate: "2026-01-31",
  requestedDelayDays: 5,
  availableFloatDays: 2
});
console.assert(result.floatUsedDays === 2);
console.assert(result.netDelayDays === 3);
console.assert(result.revisedFinishDate === "2026-02-03");
renderScheduleTimeline(result);
console.assert(document.getElementById("revised-finish-label").textContent === "2026-02-03");
```

- Enter the same values in the form and confirm the rendered USD total, `3 calendar days` of net delay, and revised finish date.

## Verified User 2 contributions

- Schedule calculation, separate date/day validation, date-only calendar arithmetic, and planned/revised timeline rendering in [`index.html`](./index.html).
- V2/V3 and Stage 3 hand counts, browser checks, and integration feedback in [`02_validation/schedule.md`](./02_validation/schedule.md).
- Schedule API, validation guidance, and demo instructions in this README and [`spec.md`](./spec.md).
- User 2's exact prompt and check history: [`prompt-log/agent-2.md`](./prompt-log/agent-2.md).
- User 2 chat export destination: [`chats/team-member-2.md`](./chats/team-member-2.md). It remains an empty destination until an actual export is supplied; no transcript is fabricated.

See [`prompts.md`](./prompts.md) for the full prompt-log and chat-archive index, and [`AGENTS.md`](./AGENTS.md) for project workflow and feature ownership.
