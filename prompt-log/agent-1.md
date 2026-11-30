# Agent 1 Prompt Log (User 1)

Append each User 1 request as a new entry. Include the teammate name, submitted prompt verbatim when available, changes, whether it worked, checks actually run, and checks marked **Unverified**. If prompt text is unavailable, ask User 1 to paste it here. Preserve prior entries.

## Entry 1

- **Teammate:** User 1
- **Name (`git config user.name`):** Jakob
- **Prompt (verbatim):**

```text
Set up our team repository for a Construction Change Order Cost Calculator. This is the setup stage only. Inspect the repo first and preserve existing work.

Use plain HTML, CSS, and JavaScript for the app. The app will use a single root index.html so we can open it directly in a browser and publish it through GitHub Pages. App code starts with the mockup in Step 4.

Use this repository layout:

AGENTS.md
spec.md
prompts.md
README.md
index.html
00_planning/
01_data/
02_validation/
03_output/
prompt-log/
  agent-1.md
  agent-2.md
  agent-3.md

Put a short README.md in each numbered folder explaining what belongs there. Use 00_planning for design notes and team contributions, 01_data for source inputs or fixtures we actually use, 02_validation for hand calculations and test results, and 03_output for screenshots and demo evidence.

In AGENTS.md, require each teammate to identify as User 1, User 2, or User 3 and use the corresponding Agent 1, Agent 2, or Agent 3 log. After each request, append the submitted prompt verbatim when available, what changed, and whether it worked. Record checks actually run and mark unverified checks. Preserve other teammates’ entries. If the prompt text is unavailable, ask that teammate to paste it into their log. The root prompts.md is the index linking to all three logs.

Document folder placement, feature ownership, and the shared index.html workflow. User 3 owns the page structure and integration. User 1 owns the cost functions and rendering. User 2 owns the schedule functions and rendering. Merge the mockup first. For later stages, sync with main and coordinate before editing the same region. Each teammate reviews their own diff and authorizes any Git commands before the agent runs them.

Show me the resulting structure and identify any setup items that need a team decision.
```

- **Changed:** Added the setup spec and minimal root page placeholder; documented folder placement, ownership, mockup-first sequencing, shared-page coordination, prompt-log rules, and Git authorization; added the numbered-folder READMEs, three log files, and root log index while retaining the existing repository guidance, README context, and historical prompt-log entry.
- **Checks run:** All five setup validation cases in `spec.md` passed using a Python standard-library check: required files/directories, prompt-log links, workflow/ownership requirements, root HTML placeholder, and required prompt-log fields.
- **Unverified:** Direct-browser rendering and GitHub Pages publication have not been tested; there is no calculator implementation at this setup stage.
- **Worked:** Yes; all setup validation cases passed.

## Entry 2

- **Teammate:** User 1
- **Name (`git config user.name`):** Jakob
- **Prompt (verbatim):** `commit changes`
- **Changed:** Committed the validated setup files and rebased the setup commit onto the latest `main`, preserving the existing project-spec draft and prompt-log entry found during sync.
- **Checks run:** All five setup validation cases passed after integrating the existing project-spec draft.
- **Unverified:** The final push retry is pending; direct-browser rendering and GitHub Pages publication have not been tested.
- **Worked:** Yes; the requested commit completed. The push is being retried after remote changes were synchronized.
