---
alwaysApply: false
applyTo: "**/AGENTS.md,**/AGENTS.md.*,**/CLAUDE.md,**/CLAUDE.md.*,**/GEMINI.md,**/GEMINI.md.*,**/copilot-instructions.md,**/copilot-instructions.md.*,**/*.instructions.md,**/*.instructions.md.*,**/*.prompt.md,**/*.prompt.md.*,**/*.agent.md,**/*.agent.md.*,**/*.mdc,**/*.mdc.*,**/skills/**/*.md,**/skills/**/*.md.*,**/agents/*.md,**/agents/*.md.*,**/commands/**/*.md,**/commands/**/*.md.*,**/.claude/rules/**/*.md,**/.claude/rules/**/*.md.*"
description: Agent doc conventions (AGENTS.md, rule files, skills)
globs: ["**/AGENTS.md", "**/AGENTS.md.*", "**/CLAUDE.md", "**/CLAUDE.md.*", "**/GEMINI.md", "**/GEMINI.md.*", "**/copilot-instructions.md", "**/copilot-instructions.md.*", "**/*.instructions.md", "**/*.instructions.md.*", "**/*.prompt.md", "**/*.prompt.md.*", "**/*.agent.md", "**/*.agent.md.*", "**/*.mdc", "**/*.mdc.*", "**/skills/**/*.md", "**/skills/**/*.md.*", "**/agents/*.md", "**/agents/*.md.*", "**/commands/**/*.md", "**/commands/**/*.md.*", "**/.claude/rules/**/*.md", "**/.claude/rules/**/*.md.*"]
paths: ["**/AGENTS.md", "**/AGENTS.md.*", "**/CLAUDE.md", "**/CLAUDE.md.*", "**/GEMINI.md", "**/GEMINI.md.*", "**/copilot-instructions.md", "**/copilot-instructions.md.*", "**/*.instructions.md", "**/*.instructions.md.*", "**/*.prompt.md", "**/*.prompt.md.*", "**/*.agent.md", "**/*.agent.md.*", "**/*.mdc", "**/*.mdc.*", "**/skills/**/*.md", "**/skills/**/*.md.*", "**/agents/*.md", "**/agents/*.md.*", "**/commands/**/*.md", "**/commands/**/*.md.*", "**/.claude/rules/**/*.md", "**/.claude/rules/**/*.md.*"]
trigger: glob
---

# Agent docs

These rules cover the files an agent reads (AGENTS.md, CLAUDE.md, rule files, skills, agents, commands, prompts), and override the markdown rules where the two differ.
Run the `agents-doc` skill on any of them, and `writing-for-agents` for the writing, when available.

- Write a line only when it changes the agent's behaviour against its default.
- State the target behaviour, and keep a prohibition only as a guardrail beside it.
- Name a recurring idea with one existing word, and reuse that word instead of restating the idea.
- Give each meaning one home, and point to it from elsewhere.
- Leave to the environment what one read of it shows (a manifest, `--help`, the layout), and write what nothing in it states (a convention, a reason, a trap).
- In a file shipped to other repositories (a rule file, a skill), write what holds in one you've never opened, naming the class of mistake rather than the incident that showed it.
- Mark an example as one (*e.g.*), keep it neutral of any repository, and keep it from reading as the full list.
- Fold a new fact into the line that already covers it, let the file grow only when the fact justifies it, and propose any deletion outside the request.
- End each procedure step on a done criterion.
- Test a changed rule or skill in a session started after the change, since a runtime loads them at launch.
- Write a new bullet as one fact on one line, and number a procedure whose steps run in order.
- Write a command exactly and runnable, and note the flag or quirk that would make an agent misread its result.
- Reword the user's input to fit the file.
