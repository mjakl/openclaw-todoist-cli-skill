# AGENTS.md

Guidance for agents/maintainers working in this repository.

## Purpose

Maintain `skills/todoist-cli/SKILL.md` as an OpenClaw-compatible skill that tracks the latest capabilities of `@doist/todoist-cli`.

## Canonical sources

Always treat upstream `todoist-cli` as source of truth:
- `src/lib/skills/content.ts` — upstream command reference text
- `src/commands/*.ts` — authoritative command/flag behavior
- `README.md` and `CHANGELOG.md` — setup and release notes

Repository: https://github.com/Doist/todoist-cli

## Non-negotiable format requirements

For `skills/todoist-cli/SKILL.md`:
- Keep YAML frontmatter with at least:
  - `name`
  - `description`
- Keep OpenClaw metadata JSON on one line when used:
  - `metadata: {"openclaw":{...}}`
- Keep skill name aligned with folder name (`todoist-cli`).

## Update procedure

1. Fetch upstream changes (new commands/options/features).
2. Diff upstream command reference and command implementations.
3. Update local `SKILL.md` command sections and examples.
4. Preserve/refresh high-level context sections (not just CLI syntax):
   - What this skill provides
   - Assistant behavior and context
   - Typical intent-to-workflow mapping
5. Re-check install/auth instructions.
6. Do a consistency pass for renamed/removed flags and commands.

## Editing rules

- Prefer clear, task-oriented guidance over exhaustive prose.
- Keep examples realistic and copy-pasteable.
- For destructive actions (`delete`, `archive`, bulk complete), retain confirm-first guidance.
- Do not add extra docs/files unless explicitly requested.

## Suggested verification checklist

Before committing:
- [ ] Every newly added upstream command is reflected (or intentionally omitted with reason).
- [ ] No outdated flags/subcommands remain.
- [ ] Frontmatter is valid and minimal.
- [ ] Setup/auth commands still work as documented.
- [ ] Skill still reads as workflow guidance, not raw command dump.

## Commit note convention

Include upstream provenance when syncing:
- Upstream repo ref (tag or commit SHA)
- Short summary of what changed in skill content

Example:

```text
sync: todoist-cli skill from upstream <sha> (add project move, update reminders)
```
