---
name: ask-opencode
description: "Delegate read-only tasks to the opencode CLI. Triggers: ask opencode, use opencode, run opencode."
---

# ask-opencode

## Preconditions

1. **opencode CLI installed** — `opencode --version` should succeed
2. **AI provider configured** — `opencode providers list` must show at least one working provider
3. **Permission config exists** — check for `opencode.json` in the working directory

If `opencode.json` is missing, create it:

```bash
cat > opencode.json << 'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "read": "allow",
    "list": "allow",
    "glob": "allow",
    "grep": "allow",
    "external_directory": "allow",
    "bash": {"ls *": "allow", "cat *": "allow", "find *": "allow"},
    "edit": "deny",
    "websearch": "allow",
    "webfetch": "allow"
  }
}
EOF
```

## Workflow

### 1. Verify setup

```bash
opencode providers list
opencode models
```

**If no providers** → STOP. Ask user to configure one (see README.md for setup guide). Free models are currently unavailable.

### 2. Select model

- User provided → use it
- User did not provide → recommend `kimi-coding-plan/kimi-for-coding` or `kimi-for-coding/k2p5`, ask user to confirm

### 3. Run opencode

```bash
opencode run "READ ONLY MODE - do not edit or create any files. <task>" -m <model> 2>&1
```

**Timeout:** 180000 ms default, 300000 ms for large tasks.

### 4. Parallel instances (optional)

Spawn multiple `opencode run` calls in a single message for multi-angle exploration.

## Fallback

If `opencode.json` cannot be created, `--dangerously-skip-permissions` is available as a last resort. Not recommended for regular use.

## Constraints

- Read-only only — never delegate edit, write, build, or fix tasks
- Never skip model selection step
