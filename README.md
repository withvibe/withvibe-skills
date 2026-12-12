# withvibe-skills

Claude Code skills for [WithVibe](https://withvibe.dev), packaged as a Claude
Code plugin.

| Skill | What it does |
| --- | --- |
| [`install-withvibe`](skills/install-withvibe/SKILL.md) | Walks a first-time user through installing the WithVibe stack on their laptop or server. |
| [`withvibe-plugin-creator`](skills/withvibe-plugin-creator/SKILL.md) | Helps a developer scaffold and ship a new WithVibe plugin (manifest, Dockerfile, HTTP server with health/UI/MCP). |
| [`verify-backward-compatibility`](skills/verify-backward-compatibility/SKILL.md) | For people working **on** WithVibe: checks a change set for anything that breaks an existing install, an old CLI, or a published plugin. |

## Install

You'll need [Claude Code](https://docs.claude.com/en/docs/claude-code) installed.

The skills can be loaded into Claude Code in two ways:

### As a Claude Code plugin (one command)

When a marketplace is configured that includes this repo, install with:

```
/plugin install withvibe-skills@<marketplace-name>
```

After install, the skills auto-load in any Claude Code session and are
triggered automatically by relevant user prompts (e.g. "install withvibe",
"build a withvibe plugin").

### Manually (clone + symlink)

```bash
git clone https://github.com/withvibe/withvibe-skills.git
ln -s "$PWD/withvibe-skills/skills/install-withvibe" ~/.claude/skills/install-withvibe
ln -s "$PWD/withvibe-skills/skills/withvibe-plugin-creator" ~/.claude/skills/withvibe-plugin-creator
ln -s "$PWD/withvibe-skills/skills/verify-backward-compatibility" ~/.claude/skills/verify-backward-compatibility
```

Then restart Claude Code; the skills appear in the available-skills list.

## How a "skill" works

Each skill is a single `SKILL.md` file with YAML frontmatter declaring `name`
and `description`. Claude Code reads the descriptions to decide which skill
to load for a given prompt. The body of `SKILL.md` is the instructions Claude
follows once the skill is triggered.

If you want to write your own, see Anthropic's
[Claude Code plugin guide](https://docs.claude.com/en/docs/claude-code/plugins).

## Contributing

Issues and PRs welcome. Keep skills focused on a single task — split rather
than grow. Document *why* a recommendation exists, not just *what* to do, so
the model can judge edge cases.

## License

[Apache License 2.0](LICENSE) — see [NOTICE](NOTICE) for attribution.

Related WithVibe repos:
- [withvibe/withvibe](https://github.com/withvibe/withvibe) — the server stack (open source, AGPL-3.0).
- [withvibe/withvibe-cli](https://github.com/withvibe/withvibe-cli) — the installer CLI (Apache 2.0).
