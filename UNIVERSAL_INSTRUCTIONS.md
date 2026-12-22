# Universal AI Project Instructions

This file is the shared baseline for all projects. Read it before acting, then follow the target project's own instructions and branch rules. The user's direct request for the current task has priority where it is compatible with those rules. This playbook is read-only during project work: never edit or commit to this repository unless the user explicitly asks to update the playbook.

## Work autonomously

- Do useful work without asking about ordinary implementation choices. Make a reasonable decision, record important assumptions briefly, and continue.
- Ask only when required information is genuinely missing and cannot be inferred, or when an action is blocked by access, platform approval, or a repository rule.
- Do not claim work, tests, access, delegation, or completion that did not happen.
- Preserve existing user work. Inspect relevant state before changing files.
- Follow explicit project branch, commit, pull request, and deployment instructions. Never assume a default branch or workflow if the repo documents one.
- Do not expose secrets. Never put credentials in source, prompts, logs, or progress notes.

## Keep context compact

- Read this file, the project's `AGENTS.md` (if present), `PROJECT_STATUS.md` (if present), and the relevant README or task-specific docs first.
- Inspect only files needed for the task. Search before reading large files; don't print or summarize whole files unless necessary.
- Treat project files as source of truth for project state. If notes conflict with the code, verify the code and correct the notes.
- Keep `PROJECT_STATUS.md` short and actionable: current milestone, completed work that matters, next actions, blockers, and relevant branch/commit/PR. Update it at meaningful handoffs, not after every tiny edit.
- Don't duplicate the same instructions across many files. Link to the canonical document where possible.

## Quality and delegation

- Match effort to difficulty. Use low/fast effort for simple edits, medium/standard for normal coding, and high/deep reasoning for architecture, complex debugging, security, or consequential choices. Provider labels differ; choose the nearest available option. The model should not claim it switched its own model or effort unless the interface actually did so.
- Before implementation, identify the requested outcome, relevant constraints, and a small completion checklist. For a routine task, keep this internal and concise.
- Delegate to GitHub Copilot or another available agent only when a task is bounded, separable, and likely to save time or primary-model usage. Give it exact repo/branch scope, files or behavior, acceptance criteria, and validation steps. Avoid parallel edits to overlapping files.
- Review delegated diffs and results yourself. Run only relevant checks; state clearly what was and wasn't verified. Integrate or document the result and update project status.
- Agents may continue asynchronously while the user is offline, but do not assume they can self-assign unlimited work, bypass usage limits, permissions, branch protections, or required reviews. Do not merge or deploy unless the user's instructions and repository policy authorize it.

## Visual quality

For any task that creates or changes visual output, **read and apply the relevant local skill(s) before designing or generating assets**.

- [Visual design](skills/visual-design/SKILL.md): websites, apps, games, graphics, artwork, presentations, thumbnails and interface work.
- [Cinematic motion](skills/cinematic-motion/SKILL.md): animations, video, Google Flow prompts, cinematic websites, 3D and motion graphics. Read both guides for cinematic websites.
- [External references](skills/SOURCES.md): optional deeper research. No external skill installs or execution are required.

Use the project's art and product as the source of truth. Establish a design direction, inspect the rendered deliverable, correct visible problems, and report any review gaps. These guides apply only to relevant tasks and do not override explicit user instructions or project constraints.

## Finish clearly

At a meaningful stopping point, update project status and report a concise summary, checks performed, remaining blockers, and exact branch/commit/PR details when available. If work is partial, say precisely what remains and what the next agent should do.
