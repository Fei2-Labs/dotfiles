# AI Agent Dotfiles

One-command setup for AI coding agent configuration across machines and tools.

## What this does

- Installs global rules for **Kiro**, **Claude Code**, and **Codex**
- Syncs skills from multiple sources into `~/.agent/skills/`
- Links the `skillgenie` CLI to your PATH

## Quick start

```bash
git clone https://github.com/Fei2-Labs/dotfiles.git ~/.dotfiles-ai
~/.dotfiles-ai/setup.sh
```

## Modes

| Command | Behavior |
|---------|----------|
| `./setup.sh` | Safe mode — adds/updates skills without removing existing ones |
| `./setup.sh --full` | Full rebuild — clears `~/.agent/skills/` and reinstalls from manifest only |

> **Note:** If you already have skills in `~/.agent/skills/`, the default mode will not touch them. Use `--full` only if you want a clean slate managed entirely by this manifest.

## Structure

```
rules/              → Global agent behavior rules (split by topic)
templates/          → Project AGENTS.md templates
skills.yaml         → Declares all skill sources (local + remote)
setup.sh            → One-command installer
```

## Agent compatibility

| Agent | How rules are loaded |
|-------|---------------------|
| Kiro | Symlinks individual files to `~/.kiro/steering/` |
| Claude Code | Concatenates into `~/.claude/CLAUDE.md` |
| Codex | Concatenates into `~/.config/codex/instructions.md` |

## Skills management

Skills come from three sources:

1. **Local** — [Fei2-Labs/skill-genie](https://github.com/Fei2-Labs/skill-genie) (my own skills)
2. **Remote** — Third-party repos declared in `skills.yaml`
3. **Bundled** — Registry-installed skills (not managed by this repo)

Use `skillgenie list` and `skillgenie read <name>` to discover and load skills.

## License

MIT © Feifei Kosonen
