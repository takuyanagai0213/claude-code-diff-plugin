# claude-code-diff

Reverse-engineer Claude Code binaries to discover unreleased features before they're announced.

## What it does

Compares Claude Code binary versions using `strings` and `diff` to find:

- **New telemetry events** (`tengu_*`) — tracks what features Anthropic is measuring
- **New environment variables** (`CLAUDE_CODE_*`) — reveals feature flags and experiments
- **A/B test codenames** — identifies staged rollout experiments
- **Feature-specific changes** — hooks, MCP, plugins, agents, voice, channels, etc.
- **Cognitive architecture mapping** — maps findings to human cognitive functions

## How I found Auto-Dream

Using this plugin, I discovered Anthropic's unreleased **Auto-Dream** feature — background memory consolidation that runs after sessions, named after the cognitive process of sleep-based memory consolidation:

> "You are performing a dream — a reflective pass over your memory files. Synthesize what you've learned recently into durable, well-organized memories so that future sessions can orient quickly."

I also found Voice Mode (full implementation), Channels, Speculation (pre-execution), and CCR (Cloud Code Run) — all before they were publicly announced.

## Install

```bash
/plugin install claude-code-diff@claude-code-diff-marketplace
```

Or test locally:

```bash
claude --plugin-dir /path/to/claude-code-diff-plugin
```

## Usage

```
/claude-code-diff
```

Or just ask:

- "What's new in the latest Claude Code binary?"
- "Any unreleased features in Claude Code?"
- "Diff the Claude Code versions"

## Requirements

- At least 2 Claude Code versions in `~/.local/share/claude/versions/`
- `strings` command (pre-installed on macOS/Linux)

## Example Output

```
# Claude Code Binary Analysis (2026-03-21)

## Overview
Claude Code v2.1.81 vs v2.1.79

- Telemetry events: 758 → 786 (+28)
- Environment variables: 160 → 161
- Binary size: 191.8MB → 193.3MB

## New Telemetry Events
| Event | Likely Feature |
|-------|---------------|
| tengu_auto_dream_toggled | Background memory consolidation |
| tengu_mcp_channel_flags | Channel feature gating |
| tengu_voice_silent_drop_replay | Voice mode improvement |
| tengu_time_based_microcompact | Automatic context management |
| tengu_review_remote_launched | Remote code review |

## Cognitive Architecture Mapping
| Human Cognition | Claude Code Feature | Status |
|----------------|-------------------|--------|
| Sleep memory consolidation | Auto-Dream | New |
| Hearing | Voice Mode | Full implementation |
| Peripheral awareness | Channels | New |
| Intuition | Speculation | New |
```

## Why this matters

Anthropic isn't building a coding tool. They're building a **cognitive architecture**. This plugin lets you see where they're heading before they announce it.

The template gives you day one. The flywheel gives you day 100.

## License

MIT

## Author

[Flywheel Engineer](https://github.com/takuyanagai0213/flywheel) — Context engineering × harness engineering. The only moat in the AI era is context, not tools.
