# AI Project Playbook

Reusable instructions and prompts for carrying a project across ChatGPT, Claude, Gemini, GitHub Copilot, and other coding agents.

## Quick start

1. Read [Universal Instructions](UNIVERSAL_INSTRUCTIONS.md).
2. For a new project, use [Prompt 1: Start a project](prompts/01-start-project.md).
3. For an existing project or a handoff to another AI, use [Prompt 2: Continue a project](prompts/02-continue-project.md).
4. Before ending a work session, use [Prompt 3: Handoff and update](prompts/03-handoff.md).

Give the AI both this playbook URL and the project repository URL. It must read this repo as guidance and make project changes only in the project repo.

## Visual quality skills

The universal instructions now route visual tasks to the relevant guide. Agents using this playbook must read the selected guide before design or media work; it does not depend on an agent's native skill installer.

- [Visual design](skills/visual-design/SKILL.md) — distinctive art direction, UI and visual quality checks.
- [Cinematic motion](skills/cinematic-motion/SKILL.md) — reference images, shot planning, Google Flow prompts, interactive 3D, performance and video review.
- [External design references](skills/SOURCES.md) — curated sources, loaded only when needed.

## Token and effort guidance

The prompts tell the AI to read the short status and relevant files first, avoid dumping whole files or repeating context, and choose effort based on task complexity. Model names and effort controls differ between providers; use the closest available setting. No prompt can change the model or effort setting in the app automatically.

## GitHub agents

When available and useful, GitHub Copilot or another enabled coding agent may handle a small, clearly bounded task. The primary AI remains responsible for planning, checking the result, resolving conflicts, and updating project status. Cloud agents may run asynchronously, but their availability, permissions, and usage limits depend on GitHub settings and plan.

## Suggested files in each project repo

- `AGENTS.md`: concise repo-specific instructions for coding agents.
- `README.md`: project purpose, setup, and usage.
- `PROJECT_STATUS.md`: current state, next steps, blockers, and important recent decisions.
- Add architecture or decision documents only when they provide durable context. Keep status concise; don't turn it into a full activity diary.

## Safety and access

Never put passwords, API keys, private tokens, or other secrets in prompts or tracked files. If an AI cannot access the playbook or project repo, it should say what access or files are missing instead of pretending it read them. Project instructions and repository protections still apply.
