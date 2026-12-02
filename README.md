# Construction Change Order Cost Calculator

Team project for a construction change-order cost calculator. The app will use plain HTML, CSS, and JavaScript in the root `index.html`, which can be opened directly in a browser and published with GitHub Pages.

The repository contains the approved minimal V1 calculator in the root `index.html`. It runs directly in a browser without a build step; see [spec.md](./spec.md) for the formulas, validation cases, team ownership, and current release limits, and [AGENTS.md](./AGENTS.md) for the shared-file workflow.

## User 2 schedule stage

Stage 3 adds a planned finish date, calendar-day validation, date-only arithmetic, and a timeline comparing planned and revised finish dates. The revised date is the planned date plus net days added. Float used is the smaller of requested delay and available float. Dates use `YYYY-MM-DD`; date calculations do not use time zones.

The schedule API is available in the browser console:

- `validateCalendarDate(value)` returns `{ ok: true, value }` or `{ ok: false, error }`.
- `validateCalendarDays(value, label)` returns `{ ok: true, value }` for a non-negative whole calendar-day count or `{ ok: false, error }`.
- `addCalendarDays(date, days)` returns `{ ok: true, value }` or a structured error.
- `calculateScheduleImpact({ plannedFinishDate, requestedDelayDays, availableFloatDays })` returns `{ ok: true, plannedFinishDate, requestedDelayDays, availableFloatDays, floatUsedDays, netDelayDays, revisedFinishDate }` or `{ ok: false, error }`.
- `renderScheduleTimeline(result)` renders the returned schedule result in the page. When the dates coincide, it places both markers together and shows a note.

To check the schedule calculation independently, open `index.html`, then run this in the browser console:

```js
const schedule = calculateScheduleImpact({
  plannedFinishDate: "2026-01-31",
  requestedDelayDays: 8,
  availableFloatDays: 5
});
console.assert(schedule.ok);
console.assert(schedule.floatUsedDays === 5);
console.assert(schedule.netDelayDays === 3);
console.assert(schedule.revisedFinishDate === "2026-02-03");
console.assert(!validateCalendarDate("2025-02-29").ok);
console.assert(!validateCalendarDays(1.5, "Requested delay").ok);
```

To verify the coincident-date display, calculate with `requestedDelayDays: 3` and `availableFloatDays: 5`, call `renderScheduleTimeline(schedule)`, and confirm the note appears and both marker positions are `50%`. The visible result also lists requested delay, float used, and net days added.

## Team prompt logs

Start at [prompts.md](./prompts.md) and use the log assigned to your team identity.

Exported AI-agent conversations belong in the matching file under [chats/](./chats/). Only actual exports should be added; prompt-log summaries are not conversation exports.

Originally, this repository was titled `Final-Project---Fish-are-Friends` and described as “Our Final project for our class.”
