# Prompt 3 — Handoff and update project status

Use this at the end of a work session or before switching AIs.

```text
Prepare a precise, compact handoff for the next AI. Do not start unrelated work.

SHARED PLAYBOOK (read-only): https://github.com/GlitchedPhoenix38/ai-project-playbook
PROJECT REPOSITORY: [PROJECT_REPOSITORY_URL]
CURRENT TASK: [SHORT TASK NAME]

1. Review the actual working tree, recent diff, current branch, and any delegated agent or PR status. Do not claim unverified work is complete.
2. Update the project's PROJECT_STATUS.md to include only:
   - current milestone/state;
   - meaningful completed work;
   - exact next actions;
   - blockers or decisions still needed;
   - branch and commit/PR details, if applicable;
   - checks run and results.
   Keep it concise. Do not turn it into a chronological diary or paste code.
3. If AGENTS.md or README.md became materially inaccurate, make only the necessary correction. Do not edit the shared playbook.
4. Report a short handoff: completed, unfinished, checks, branch/PR/commit, and the first action the next AI should take. State plainly if work is blocked. Do not ask me to approve ordinary choices.
```
