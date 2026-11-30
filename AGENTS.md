# Team Workflow

## Existing repository guidance

- Read `spec.md` before making a change.
- Pull from `main` before starting work. After a change passes the validation cases in `spec.md`, push it; obtain the teammate's explicit authorization before running each Git command.
- Rerun the validation cases in `spec.md` after every change.
- Use US customary units and label every number shown to the user.

## Team identity and prompt logs

- At the start of work, each teammate must identify as **User 1**, **User 2**, or **User 3** and use the matching prompt log and chat archive: User 1 → `prompt-log/agent-1.md` and `chats/team-member-1.md`; User 2 → `prompt-log/agent-2.md` and `chats/team-member-2.md`; User 3 → `prompt-log/agent-3.md` and `chats/team-member-3.md`.
- After each request, append an entry to that teammate's log with their name, the submitted prompt verbatim when available, what changed, whether it worked, and the checks actually run. Clearly mark checks that were not run as **Unverified**.
- Preserve all existing entries; do not overwrite or rewrite another teammate's log.
- If the submitted prompt text is unavailable, ask that teammate to paste it into their log. Do not invent or paraphrase it as verbatim.
- Store each teammate's actual exported AI-agent conversations in their corresponding `chats/` file. Append exports without replacing earlier ones; do not fabricate transcripts or treat prompt-log summaries as chat exports. If no export is available, leave the file's empty-destination notice in place.
- `prompts.md` is the index linking to all three teammate logs.

## Project layout

- `00_planning/`: design notes and team contributions.
- `01_data/`: source inputs or fixtures actually used by the app.
- `02_validation/`: hand calculations and test results.
- `03_output/`: screenshots and demo evidence.
- `prompt-log/`: the three append-only teammate prompt logs.
- `chats/`: exported AI-agent conversations, separated by team member.
- Keep the app in the single root `index.html` so it can be opened directly and published through GitHub Pages. Use plain HTML, CSS, and JavaScript; do not add a build step or framework.

## Feature ownership and shared page

- **User 3** owns the page structure and integration in `index.html`.
- **User 1** owns cost-calculation functions and their rendering.
- **User 2** owns schedule functions and their rendering.
- The team approved an integrated minimal V1 mockup and calculator. Keep future changes within the assigned feature ownership and coordinate shared-page integration with User 3.
- For later stages, sync with `main` and coordinate with the other owners before editing the same region of `index.html`.
- Keep changes in the shared `index.html` focused on the assigned feature and coordinate integration with User 3.

## Review and Git operations

- Each teammate reviews their own diff before proposing it for integration.
- An agent must not run a Git command for a teammate without that teammate's explicit authorization for the command.
- Sync with `main` before later-stage work, following the authorization rule above.
