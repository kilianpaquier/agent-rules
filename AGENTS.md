# agent-rules

Personal agent rules, shipped as an [**APM**](https://microsoft.github.io/apm/) package and as a plugin.
Read the [README.md](README.md) compatibility table before changing a manifest or a frontmatter key, since it says which manifest and `rules/` format each runtime reads.

## Rule files

- Edit `.apm/instructions/<name>.instructions.md`, the one source.
- Its `rules/<name>.md` ([**Antigravity**](https://antigravity.google), [**Devin**](https://devin.ai)) and `rules/<name>.mdc` ([**Cursor**](https://cursor.com)) are relative symlinks to it.
- A new rule file gets both symlinks and a line in the README "Instructions" list.
- Place behaviour for every task in `global`, a rule for every code or config file in `code`, a rule for agent docs in `agent-docs`, and a file-type rule in its own file.
- Open a language file with its sources, and say that its rules override them.
- List the sources in order when a skill covers the language, the skill first (invoked and never read online), then the official guides.
- Otherwise, write one "Follow … alongside these rules" line.
- Each runtime reads its own frontmatter keys, so a glob-scoped rule file carries all six: `alwaysApply`, `applyTo`, `description`, `globs`, `paths`, `trigger`.
- The glob keys of a glob-scoped file **mirror** each other, with the same patterns in `applyTo` (a comma string), `globs` and `paths` (arrays).
- A glob-scoped file sets `alwaysApply: false` and `trigger: glob`.
- The `global` file carries `alwaysApply: true` and `trigger: always_on` and no glob key, since their absence is what loads it at launch.
- Keep `trigger` on every file, since **Antigravity** silently drops a rule whose `trigger` is missing or unknown.

Done when the file carries the keys of its kind, both symlinks and its README line.

## Versions

- No [**semantic-release**](https://semantic-release.gitbook.io), CI or [**pre-commit**](https://pre-commit.com) runs here.
- Bump `version` by hand only when asked, in `apm.yml`, `plugin.json`, `plugin.yaml`, `.claude-plugin/plugin.json` and `.cursor-plugin/plugin.json` together.
