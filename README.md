# ask-opencode

Delegate read-only text/context tasks to the [OpenCode](https://opencode.ai) CLI agent.

**OpenCode CLI:** https://opencode.ai/docs/cli/
**Install:** `curl -fsSL https://opencode.ai/install | bash`

## Setup

### 1. Install OpenCode CLI

```bash
curl -fsSL https://opencode.ai/install | bash
```

### 2. Configure an AI provider

OpenCode requires a configured provider. Free models are currently unavailable.

**Option A: Kimi (recommended)**
Configure via ccswitch or edit `~/.local/share/opencode/auth.json`:
```json
{
  "kimi-coding-plan": {
    "type": "api",
    "key": "your-key-here"
  }
}
```

**Option B: OpenCode Zen**
Add a payment method at https://opencode.ai/workspace/billing

Verify with: `opencode providers list`

### 3. Configure permissions

Create `opencode.json` in your working directory:

```json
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
```

This avoids interactive permission prompts. See [references/CLI.md](references/CLI.md) for all permission keys.

## Usage

Trigger phrases:
- `ask opencode: <task>`
- `use opencode: <task>`
- `run opencode: <task>`

## Directory Structure

```
ask-opencode/
├── SKILL.md         # Agent execution guide
├── README.md        # This setup guide
└── references/
    └── CLI.md       # Full CLI reference
```

## Credits

[Jiaxin Kou 寇佳新](https://github.com/kjx-talesofai) · [Neta Art 捏Ta](https://www.neta.art)

Thanks to [OpenCode](https://opencode.ai) for the excellent CLI agent.

MIT License © 2026 Jiaxin Kou 寇佳新
