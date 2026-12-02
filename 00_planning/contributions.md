# Team Contributions and Final Demo

This report distinguishes verified GitHub history from local browser validation. A passing browser check is not a substitute for peer review. Repository history and pull-request state were checked through GitHub during this work.

## Contributions

| Teammate | Verified work | Repository evidence |
|---|---|---|
| **User 1 — Jakob** | Owns cost calculation and cost rendering. Implemented the integer-cent material/labor calculation, validation, cost breakdown, and budget visuals; documented independent cost checks and small-value/zero cases. Provides the cost-chart portion of the final demo. | [Merged PR #1](https://github.com/omnimiyamoto/Final-Project---Fish-are-Friends/pull/1); [User 1 prompt log](../prompt-log/agent-1.md); [cost validation](../02_validation/cost.md). |
| **User 2 — Omni** | Owns schedule calculation and timeline rendering. Implemented calendar-day float handling, date-only finish calculations, schedule timeline, and schedule validation; added the README demo and screenshots. Provides the timeline portion of the final demo. No separate User 2 pull request appears in the repository's pull-request list; the feature is present in main-branch commits. | [Schedule/timeline implementation commit](https://github.com/omnimiyamoto/Final-Project---Fish-are-Friends/commit/c95d2eb0feaea3b887b9cf3f9a041310f2ff9433); [schedule integration fix](https://github.com/omnimiyamoto/Final-Project---Fish-are-Friends/commit/95e09390900e143f9894ef8dd4db19e1c80f794e); [User 2 merge commit](https://github.com/omnimiyamoto/Final-Project---Fish-are-Friends/commit/f76f7487f7eed394abb77257fc68c292e2f098ea); [demo/screenshots commit](https://github.com/omnimiyamoto/Final-Project---Fish-are-Friends/commit/02ef16730f430fb5516b75d6b5422f9c75319fbf); [User 2 prompt log](../prompt-log/agent-2.md); [schedule validation](../02_validation/schedule.md). |
| **User 3 — Alakai Gonsalves** | Owns the page structure and integration. Built the Stage 1 mockup and Stage 4 form integration; added the Stage 5 owner summary and Stage 6 optional comparison in the current workspace, reusing the existing cost and schedule functions. Recorded integrated browser validation, comparison evidence, and demo checks. Compares the options in the final demo. | [User 3 PR #2](https://github.com/omnimiyamoto/Final-Project---Fish-are-Friends/pull/2) is open and contains the earlier Stage 4 work; [Stage 4 commit](https://github.com/omnimiyamoto/Final-Project---Fish-are-Friends/commit/df1dae86dfab6ee62b0d0178531a36ec485bd481); [User 3 prompt log](../prompt-log/agent-3.md); [integrated validation](../02_validation/integration.md). |

### Pull requests and peer review

- PR #1 is merged into `main`.
- PR #2 is open from `user3/agent3-work` into `main`; it has not been merged.
- The GitHub review query returned no submitted reviews for either pull request, and PR #2 has no review threads. Do not describe the work as having formal peer review.
- User 2's schedule implementation is present in commits on `main`; the GitHub pull-request list contained no separate User 2 PR.
- The Stage 5/Stage 6 implementation and this report are local, uncommitted work on `user3/stage5-owner-summary`; they are not included in PR #2, whose GitHub head remains the earlier Stage 4 commit. User 1/User 2 approval of the Stage 6 comparison scales/timeline and actual Stage 5 V6 print acceptance remain pending. No commit, push, or merge was performed for this work.

## Validation and demo readiness

- User 1's cost validation covers the integer-cent calculation, chart proportions, zero values, and the `$0.30 USD` small-value case. See [`02_validation/cost.md`](../02_validation/cost.md).
- User 2's schedule validation covers float boundaries, date validation, calendar arithmetic, timeline markers, and monotonicity. See [`02_validation/schedule.md`](../02_validation/schedule.md).
- User 3's integration record covers V1-V6 regression and the provisional V7-V9 comparison, including shared scales, exact differences, ties, partial Option B, reset, print-media state, and responsive browser runs. See [`02_validation/integration.md`](../02_validation/integration.md).
- Proposed final demo assignments: **User 1** explains the material/labor cost chart; **User 2** shows the planned/revised schedule timeline; **User 3** compares A and B. Load Demo starts A float at `2` calendar days. Changing it to `5` calendar days makes both options finish `2026-12-18`, while A remains `$750.00 USD` lower. Stage 6 team approval remains pending.
- Browser verification was performed on the local `file://` app at laptop and narrow-phone CSS viewports. It does not verify the public deployment. The expected GitHub Pages URL previously returned 404, and no working live URL was provided.
- Actual print-preview pagination, clipping, and grayscale output remain unverified; print-media behavior was checked in the browser.

## Prompt and archive records

- [`prompts.md`](../prompts.md) links to the three teammate prompt logs and named chat archives.
- [`prompt-log/agent-3.md`](../prompt-log/agent-3.md) is the User 3 record; [`chats/team-member-3.md`](../chats/team-member-3.md) still contains its empty-destination notice because no actual User 3 chat export was supplied.
- The User 1 and User 2 archive files also retain their empty-destination notices. No conversation transcript has been fabricated.

## Documentation corrections proposed for team review

These are recommendations, not changes to teammate-owned documentation:

1. Update [`README.md`](../README.md): it says the current app has no separate cost bars and documents an older single-option example. The current local app has material/labor and budget bars, the owner summary, and an optional two-option comparison. Refresh the demo steps and screenshots after a live deployment is available.
2. Update [`00_planning/user-1-contribution.md`](./user-1-contribution.md): it says PR #1 is open/unmerged and describes Stage 5 as pending. GitHub now reports PR #1 merged; the owner summary and Option B are present in the current local app. Preserve the distinction between local implementation, merged work, and unverified deployment/print preview.
3. Keep [`spec.md`](../spec.md) clear that Stage 6 is provisional pending User 1/User 2 approval and the Stage 5 V6 print-preview acceptance. V7 now describes the original A float of `2` calendar days and the Step 7 live change to `5` calendar days.
4. Replace the expected Pages URL and old screenshots with the actual deployment address and current screenshots only after deployment is verified.
