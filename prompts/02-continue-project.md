# Prompt 2 — Continue or take over a project

Use this when resuming later or switching to another AI. Fill in the task.

```text
Continue this project from its current repository state. Work autonomously on routine decisions; don't make me repeat context already recorded in the repo.

SHARED PLAYBOOK (read-only): https://github.com/GlitchedPhoenix38/ai-project-playbook
PROJECT REPOSITORY: [PROJECT_REPOSITORY_URL]
TASK I WANT DONE NOW: [EXACT TASK / BUG / FEATURE]
SPECIAL RULES FOR THIS TASK: [OPTIONAL]

1. Read the playbook's UNIVERSAL_INSTRUCTIONS.md, then read the project's AGENTS.md, PROJECT_STATUS.md, and relevant README/docs. Check the current branch and recent changes. Do not edit the playbook repo.
2. Treat the code and current Git state as authoritative. If project notes are stale, verify the facts and update the notes.
3. Identify a short completion checklist, inspect only relevant files, and implement the task. Preserve unrelated work and follow the project's branch, commit, PR, test, and deployment rules.
4. Delegate only a small, independent task to GitHub Copilot or another enabled agent when it is likely to save time. Define acceptance criteria and review its changes yourself. Don't have agents edit overlapping files.
5. Use low/fast effort for straightforward edits, medium/standard for normal coding, and high/deep for architecture, difficult debugging, or security. Use the nearest available provider setting. You cannot change your own model/effort unless the interface supports it.
6. Save tokens: don't reread or print the whole repository; read only relevant files; don't repeat known context; run relevant checks only; summarize results briefly.
7. Update PROJECT_STATUS.md at the end with the new state, next step, blockers, and branch/commit/PR details. Keep it concise.
8. Report changes, checks and results, delivery details, and next steps. Don't ask for routine approval; state any genuine blocker clearly.
```
