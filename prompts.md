# Prompt Log Index

- [User 1 / Agent 1](./prompt-log/agent-1.md)
- [User 2 / Agent 2](./prompt-log/agent-2.md)
- [User 3 / Agent 3](./prompt-log/agent-3.md)

## Team member chat archives

- [Team Member 1](./chats/team-member-1.md)
- [Team Member 2](./chats/team-member-2.md)
- [Team Member 3](./chats/team-member-3.md)

## Historical Prompt Log

### Team roster

- **User #1:** Teammate; name not provided.
- **User #2:** Current user; Git identity is Omni.
- **Roster note:** The pulled repository also defines a User 3 role and log; reconcile this with the earlier two-person roster.

### Initial repository setup

- **Asked:** Initialize a Git repository here, commit AGENTS.md, and publish it to GitHub as a public repository. Item 2 was blank.
- **Changed:** Added the team workflow rules to AGENTS.md and started this prompt log. Connected the local repository to the existing public GitHub repository and synced its main branch.
- **Worked:** Yes; validation passed, and the changes were pushed to the existing public repository.
- **Note:** Proceeding without spec.md was explicitly authorized.

### Creating the project specification

- **Asked:** Create spec.md focused on the app's users, screens, and platform and project structure.
- **Changed:** Added a specification template with those sections and undecided fields; the app details and platform remain open.
- **Worked:** Yes; the initial specification and prompt log were pushed to GitHub.

### Pulling latest teammate changes

- **Asked:** Pull the latest changes from GitHub and summarize what teammates changed since the last session.
- **Changed:** Pulled commit `a12b850` (`Add initial project specification`), reviewed its changes, and recorded this request.
- **Worked:** Yes; the fast-forward pull succeeded. `spec.md` does not define validation cases.

### Defining the calculator concept

- **Asked:** Define the app as a construction change order cost calculator for contractors and owners, with material and labor costs and delay duration as inputs, and direct cost increase and schedule impact as outputs.
- **Changed:** Preserved the calculator concept as historical background in spec.md; the pulled setup-stage scope remains active.
- **Worked:** Yes; the documentation changes are included in the current commit.

### Pulling the latest repository version

- **Asked:** Pull the latest version from the repository.
- **Changed:** Integrated the latest main branch while preserving the local documentation edits.
- **Worked:** Yes; the pull and conflict resolution are complete.

### Tracking team members

- **Asked:** Track the team members; clarified that User #1 is the teammate and User #2 is the current user.
- **Changed:** Recorded User 2's identity and noted that the pulled repository also defines a User 3 role.
- **Worked:** Yes; the identity and roster discrepancy are recorded.

### User 3 final demo and contribution report

- **Who:** User 3, Alakai Gonsalves.
- **Asked:** Verify the deployed app, assemble a factual contributions report, check spec/archive records, propose documentation corrections, and prepare the final comparison demo with Option A float set to `5` calendar days.
- **Changed:** Completed the local Option B comparison, updated the approved V7/V9 spec, recorded Stage 6 and V1-V6 browser results, assembled `00_planning/contributions.md`, and appended the exact request and outcome to `prompt-log/agent-3.md`.
- **Worked:** Yes locally; browser and documentation checks passed. Public deployment and actual print-preview output remain unverified, and this work was not committed or pushed.

### User 3 demo float and approval status

- **Who:** User 3, Alakai Gonsalves.
- **Asked:** Change Load Demo so A starts at `2` calendar days of float, document the live change to `5`, reconcile Option B approval language, rerun regressions, and record actual outcomes without committing, pushing, or merging.
- **Changed:** Updated the demo, V7/Step 7 validation and reproduction steps, demo instructions, and spec approval status. Recorded the exact prompt and observed results in [prompt-log/agent-3.md](./prompt-log/agent-3.md); integration evidence is in [02_validation/integration.md](./02_validation/integration.md).
- **Worked:** Yes; browser regressions V1-V6 and V7-V9 passed, including the `2`-to-`5` float demonstration, comparison reset/partial/tie cases, and responsive layouts. Team approval, actual US Letter print preview, and deployment remain pending or Unverified. No commit, push, or merge was performed.

### User 3 commit and push

- **Who:** User 3, Alakai Gonsalves.
- **Asked:** “commit and push”
- **Changed:** Committed the reviewed six-file Option B/demo/docs set as `e971f11` and pushed `user3/stage5-owner-summary`. The exact prompt and result are recorded in [prompt-log/agent-3.md](./prompt-log/agent-3.md).
- **Worked:** Yes; push succeeded. Option B review approval, actual print-preview checks, and deployment remain pending or Unverified; no merge was performed.
