# Construction Change Order Cost Calculator

A single-page tool for a contractor to prepare and explain a proposed construction change estimate. Owners can review the direct cost and schedule impact. The calculator informs that review; it does not approve or reject a change.

## What it does

- Adds material and labor costs and reports the direct-cost increase in US dollars (USD).
- Accepts a planned finish date, a requested delay, and available schedule float. Float is schedule time available to absorb a delay.
- Reports float used and net calendar days added, then calculates and displays the revised finish date on a timeline.
- Validates money precision, whole calendar-day inputs, and real calendar dates; invalid entries show field errors and no estimate.
- Includes a separate illustrative mockup above the working calculator. The mockup has example charts and values; it is static and does not calculate or feed the working form.

## Use the calculator

Open the published app or open [`index.html`](./index.html) directly in a modern browser. No packages, build step, or local server are required.

In the working form, enter material cost and labor cost in USD, a planned finish date, requested delay in calendar days, and available float in calendar days. Select **Calculate impact** to review the direct-cost result, cost breakdown, float used, net days added, and planned and revised dates. Select **Clear** to reset the form. Editing an input hides the previous estimate until you calculate again.

For example, material cost of `$125.50 USD` plus labor cost of `$74.25 USD` produces a `$199.75 USD` direct-cost increase. With a planned finish of `2026-01-31`, a requested delay of `5 calendar days`, and `2 calendar days` of available float, the result is `3 calendar days` net delay and a revised finish of `2026-02-03`.

## Run it

- **GitHub Pages:** [Open the project site](https://omnimiyamoto.github.io/Final-Project---Fish-are-Friends/). The address is the repository's Pages URL; live availability was not verifiable from this environment.
- **Local:** Open `index.html` directly in a browser. There is nothing to install.

## Screenshots

The screenshots show the working calculator with the example values above. They show the calculator form and its results; the static illustrative mockup is a separate section on the page.

![Desktop view of the calculator with direct cost and schedule results](03_output/calculator-desktop.png)

![Phone view of the calculator with direct cost and schedule results](03_output/calculator-phone.png)

## Team contributions

- **User 1:** Defined and implemented the cost calculation, cost result rendering, cost visuals, and cost validation cases. See the [User 1 contribution record](00_planning/user-1-contribution.md) and [User 1 prompt log](prompt-log/agent-1.md).
- **User 2:** Defined and implemented the schedule and float calculations, date and calendar-day validation, date-only calendar arithmetic, schedule timeline, and schedule validation cases. See [schedule validation](02_validation/schedule.md) and the [User 2 prompt log](prompt-log/agent-2.md).
- **User 3:** Built the page structure and shared form integration, added the static visual mockup, and worked on responsive presentation and app integration. See the [User 3 prompt log](prompt-log/agent-3.md).

## Sources and data

- The examples and validation fixtures use synthetic values documented in [`spec.md`](./spec.md), [`02_validation/cost.md`](02_validation/cost.md), and [`02_validation/schedule.md`](02_validation/schedule.md). The app does not use live project data or a third-party dataset.
- The schedule validation references the [U.S. Naval Observatory's leap-year explanation](https://aa.usno.navy.mil/faq/leap_years) for Gregorian leap-year rules.
- The app uses plain HTML, CSS, and JavaScript; it has no package dependencies.

## Validation and project records

- [`spec.md`](./spec.md) describes the product scope and validation cases.
- [`02_validation/cost.md`](02_validation/cost.md) and [`02_validation/schedule.md`](02_validation/schedule.md) document hand calculations and verification status.
- [`prompts.md`](./prompts.md) links to the three prompt logs and chat archive destinations.
- [`AGENTS.md`](./AGENTS.md) documents project ownership and collaboration workflow.
