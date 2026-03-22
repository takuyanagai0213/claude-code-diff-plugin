---
name: claude-code-diff
description: Reverse-engineer Claude Code binaries to discover unreleased features, telemetry changes, env vars, and A/B test codenames between versions. Run after updating Claude Code to see what changed under the hood.
---

# Claude Code Binary Diff

Analyze Claude Code binaries to discover unreleased features, telemetry events, environment variables, and A/B test codenames. Compare versions to track what Anthropic is building before it's announced.

## When to Use

- After updating Claude Code to a new version
- Weekly tracking of changes
- "What's new in the Claude Code binary?"
- "Any unreleased features?"
- "Diff the latest Claude Code version"

## Prerequisites

- Binary path: `~/.local/share/claude/versions/` (auto-installed by Claude Code)
- At least 2 versions installed for comparison

## Workflow

### Step 0: Version Check

```bash
# Current version
claude --version

# Available versions
ls ~/.local/share/claude/versions/ | sort -V
```

If only one version exists, report current version stats without diff.

### Step 1: Binary Info

```bash
LATEST=$(ls ~/.local/share/claude/versions/ | sort -V | tail -1)
PREVIOUS=$(ls ~/.local/share/claude/versions/ | sort -V | tail -2 | head -1)

echo "Latest: $LATEST"
echo "Previous: $PREVIOUS"
echo "Latest size: $(ls -la ~/.local/share/claude/versions/$LATEST | awk '{print $5}')"
echo "Previous size: $(ls -la ~/.local/share/claude/versions/$PREVIOUS | awk '{print $5}')"
```

### Step 2: Telemetry Event Diff

Internal codename: `tengu_` prefix on all telemetry events.

```bash
LATEST_BIN=~/.local/share/claude/versions/$LATEST
PREV_BIN=~/.local/share/claude/versions/$PREVIOUS

strings "$LATEST_BIN" | grep -o 'tengu_[a-z_]*' | sort -u > /tmp/cc_new_telemetry.txt
strings "$PREV_BIN" | grep -o 'tengu_[a-z_]*' | sort -u > /tmp/cc_old_telemetry.txt

echo "=== New telemetry events ==="
comm -13 /tmp/cc_old_telemetry.txt /tmp/cc_new_telemetry.txt

echo "=== Removed telemetry events ==="
comm -23 /tmp/cc_old_telemetry.txt /tmp/cc_new_telemetry.txt

echo "=== Count ==="
echo "Old: $(wc -l < /tmp/cc_old_telemetry.txt)"
echo "New: $(wc -l < /tmp/cc_new_telemetry.txt)"
```

### Step 3: Environment Variable Diff

```bash
strings "$LATEST_BIN" | grep -o 'CLAUDE_CODE_[A-Z_]*' | sort -u > /tmp/cc_new_env.txt
strings "$PREV_BIN" | grep -o 'CLAUDE_CODE_[A-Z_]*' | sort -u > /tmp/cc_old_env.txt

echo "=== New env vars ==="
comm -13 /tmp/cc_old_env.txt /tmp/cc_new_env.txt

echo "=== Removed env vars ==="
comm -23 /tmp/cc_old_env.txt /tmp/cc_new_env.txt
```

### Step 4: Feature-Specific Diffs (run in parallel)

#### 4a. Hook-related
```bash
strings "$LATEST_BIN" | grep -i hook | grep -v -E '(function|return|const|var|let|===)' | sort -u > /tmp/cc_new_hooks.txt
strings "$PREV_BIN" | grep -i hook | grep -v -E '(function|return|const|var|let|===)' | sort -u > /tmp/cc_old_hooks.txt
comm -13 /tmp/cc_old_hooks.txt /tmp/cc_new_hooks.txt | head -30
```

#### 4b. MCP/Plugin-related
```bash
strings "$LATEST_BIN" | grep -i -E 'mcp|plugin|marketplace' | grep -v -E '(function|return|const|var|let|===)' | sort -u > /tmp/cc_new_mcp.txt
strings "$PREV_BIN" | grep -i -E 'mcp|plugin|marketplace' | grep -v -E '(function|return|const|var|let|===)' | sort -u > /tmp/cc_old_mcp.txt
comm -13 /tmp/cc_old_mcp.txt /tmp/cc_new_mcp.txt | head -50
```

#### 4c. Agent/Teams-related
```bash
strings "$LATEST_BIN" | grep -i -E 'team|agent_team|subagent|worktree' | grep -v -E '(function|return|const|var|let|===)' | sort -u > /tmp/cc_new_teams.txt
strings "$PREV_BIN" | grep -i -E 'team|agent_team|subagent|worktree' | grep -v -E '(function|return|const|var|let|===)' | sort -u > /tmp/cc_old_teams.txt
comm -13 /tmp/cc_old_teams.txt /tmp/cc_new_teams.txt | head -50
```

#### 4d. New Feature Keywords
```bash
strings "$LATEST_BIN" | grep -i -E 'canvas|cron|schedule|background|parallel|memory|context|eval|observe|dream|voice|channel|speculate' | grep -v -E '(function|return|const|var|let|===)' | sort -u > /tmp/cc_new_kw.txt
strings "$PREV_BIN" | grep -i -E 'canvas|cron|schedule|background|parallel|memory|context|eval|observe|dream|voice|channel|speculate' | grep -v -E '(function|return|const|var|let|===)' | sort -u > /tmp/cc_old_kw.txt
comm -13 /tmp/cc_old_kw.txt /tmp/cc_new_kw.txt | head -50
```

#### 4e. Feature Flags
```bash
strings "$LATEST_BIN" | grep -oE '(ENABLE|DISABLE)_[A-Z_]+' | sort -u > /tmp/cc_new_flags.txt
strings "$PREV_BIN" | grep -oE '(ENABLE|DISABLE)_[A-Z_]+' | sort -u > /tmp/cc_old_flags.txt
echo "=== New feature flags ==="
comm -13 /tmp/cc_old_flags.txt /tmp/cc_new_flags.txt
```

#### 4f. A/B Test Codenames
```bash
strings "$LATEST_BIN" | grep -o 'tengu_[a-z_]*' | sort -u | grep -E '(heron|dali|ridge|alloy|harbor|dream|frost|amber|coral|slate|marble|moth|pebble|quartz|scarf|swann|bergotte|chomp|crystal|mulberry|plum|cork|quiet)' | sort -u
```

### Step 5: Generate Report

Output as a structured markdown report:

```markdown
# Claude Code Binary Analysis (YYYY-MM-DD)

## Overview
Claude Code v{latest} vs v{previous}

- Telemetry events: {old_count} → {new_count} (+{diff})
- Environment variables: {old_count} → {new_count}
- Binary size: {old_size} → {new_size}

## New Telemetry Events
| Event | Likely Feature |
|-------|---------------|

## New Environment Variables
| Variable | Likely Purpose |
|----------|---------------|

## New Feature Flags
| Flag | Likely Purpose |
|------|---------------|

## A/B Test Codenames
| Codename | Notes |
|----------|-------|

## Hook Changes
...

## MCP/Plugin Changes
...

## Cognitive Architecture Mapping
Map findings to human cognitive functions:
| Human Cognition | Claude Code Feature | Status |
|----------------|-------------------|--------|
```

## Pattern Reference

| Pattern | Meaning |
|---------|---------|
| `tengu_` prefix | Telemetry tracking for features |
| `CLAUDE_CODE_EXPERIMENTAL_` | Experimental feature flag |
| `CLAUDE_CODE_DISABLE_` | Opt-out for existing features |
| `CLAUDE_CODE_ENABLE_` | Opt-in for unreleased features |
| A/B codenames (animals, colors, names) | Staged rollout experiments |
| `_v2` suffix | Rework of existing feature |

## Tips

- Filter out JavaScript noise with `grep -v -E '(function|return|const|var|let|===)'`
- Group telemetry by prefix: `sed 's/tengu_//' | awk -F'_' '{print $1}' | sort | uniq -c | sort -rn`
- Speculation is fine but always label it: "Likely: ..." or "Possibly: ..."
- Binary strings lack context — never state guesses as facts
