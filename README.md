# openclaw-todoist-skill

OpenClaw/AgentSkills version of the Todoist CLI skill, derived from:
- https://github.com/Doist/todoist-cli
- Upstream command reference source: `src/lib/skills/content.ts`

## Repository layout

- `skills/todoist-cli/SKILL.md` — the publishable skill file for ClawHub.
- `AGENTS.md` — instructions for human/AI maintainers updating this repo.

## Source of truth

Use upstream `todoist-cli` as the authoritative source for:
- Command/subcommand/flag surface
- Behavior changes (new workflows, renamed options, removed commands)
- Setup/auth flow updates

Primary upstream files to watch:
- `src/lib/skills/content.ts` (upstream agent skill reference)
- `src/commands/*.ts` (actual command definitions)
- `README.md` (install/auth examples)
- `CHANGELOG.md` (feature additions and breaking changes)

## Update workflow (when Todoist CLI changes)

1. Clone/update upstream repo:

```bash
git clone https://github.com/Doist/todoist-cli.git /tmp/todoist-cli
# or if already cloned:
# cd /tmp/todoist-cli && git pull
```

2. Review what changed since your last sync:

```bash
cd /tmp/todoist-cli
git log --oneline -- src/commands src/lib/skills/content.ts README.md CHANGELOG.md
```

3. Update local skill file:
- Open `skills/todoist-cli/SKILL.md` in this repo.
- Sync command examples/options from upstream `src/lib/skills/content.ts`.
- Verify against real command implementations in `src/commands/*.ts` if anything is unclear.
- Keep this repo’s OpenClaw-specific context sections intact:
  - `What this skill provides`
  - `Assistant behavior and context`
  - `Typical intent-to-workflow mapping`

4. Verify setup/auth instructions still match upstream:
- Install: `npm install -g @doist/todoist-cli`
- Auth: `td auth login` / `td auth token` / `TODOIST_API_TOKEN`

5. Validate frontmatter format in `SKILL.md`:
- `name` and `description` present
- `metadata` remains single-line JSON (OpenClaw compatibility)
- Keep skill name aligned with folder name (`todoist-cli`)

6. Final quality check before publishing to ClawHub:
- No stale command names or removed flags
- No duplicate/conflicting examples
- Safety guidance retained (preview/list before destructive changes)

## Versioning recommendation

When publishing updates, include in your commit/release notes:
- Upstream `todoist-cli` commit SHA or release tag used for sync
- Summary of added/changed/removed commands reflected in `SKILL.md`

Example commit message:

```text
sync: update todoist-cli skill from upstream f71206d (project move command)
```

## Publishing

Publish `skills/todoist-cli/SKILL.md` to ClawHub using your normal ClawHub workflow.
