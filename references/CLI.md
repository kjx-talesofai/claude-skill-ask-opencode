# OpenCode CLI Reference

> **Version:** Documented for opencode CLI v1.15.x. Flags may vary across versions — run `opencode <command> --help` for the authoritative reference.

Complete reference for the OpenCode CLI commands, flags, and configuration options relevant to headless/automation usage.

## Global Flags

| Flag | Description |
|------|-------------|
| `-h, --help` | Show help |
| `-v, --version` | Show version number |
| `--print-logs` | Print logs to stderr |
| `--log-level` | Log level: DEBUG, INFO, WARN, ERROR |
| `--pure` | Run without external plugins |
| `-m, --model` | Model to use in format `provider/model` |

## Commands

### `opencode run [message..]`

Run opencode in non-interactive mode. Primary command for automation.

**Flags:**

| Flag | Short | Description |
|------|-------|-------------|
| `--command` | | The command to run |
| `--continue` | `-c` | Continue the last session |
| `--session` | `-s` | Session ID to continue |
| `--fork` | | Fork the session when continuing |
| `--share` | | Share the session |
| `--model` | `-m` | Model to use |
| `--agent` | | Agent to use |
| `--file` | `-f` | File(s) to attach |
| `--format` | | `default` or `json` |
| `--title` | | Session title |
| `--attach` | | Attach to running server |
| `--password` | `-p` | Basic auth password |
| `--username` | `-u` | Basic auth username |
| `--dir` | | Directory to run in |
| `--port` | | Port for local server |
| `--variant` | | Model variant |
| `--thinking` | | Show thinking blocks |
| `--dangerously-skip-permissions` | | Auto-approve permissions not explicitly denied |
| `--replay` | | Replay visible session history |
| `--replay-limit` | | Cap replay to N messages |
| `-i, --interactive` | | Run in interactive mode |
| `--demo` | | Enable demo slash commands |

**Examples:**

```bash
# One-shot prompt
opencode run "Explain closures in JavaScript" -m provider/model

# With file attachment
opencode run "Review this code" -m provider/model --file ./src/auth.ts

# JSON output for scripting
opencode run "Summarize" -m provider/model --format json

# Attach to persistent server
opencode run "Continue task" --attach http://localhost:4096

# Auto-approve permissions (fallback mode)
opencode run "Explore codebase" -m provider/model --dangerously-skip-permissions
```

### `opencode serve`

Start a headless OpenCode server for API access.

**Flags:**

| Flag | Default | Description |
|------|---------|-------------|
| `--port` | 0 | Port to listen on |
| `--hostname` | 127.0.0.1 | Hostname to listen on |
| `--mdns` | false | Enable mDNS service discovery |
| `--mdns-domain` | opencode.local | Custom mDNS domain |
| `--cors` | [] | Additional CORS domains |

**Example:**

```bash
opencode serve --port 4096 --hostname 127.0.0.1
```

**Note:** If `OPENCODE_SERVER_PASSWORD` is not set, the server starts unsecured.

### `opencode web`

Start a headless server with a web interface.

**Flags:** Same as `serve`.

### `opencode models [provider]`

List all available models from configured providers.

**Flags:**

| Flag | Description |
|------|-------------|
| `--refresh` | Refresh models cache from remote |
| `--verbose` | Include metadata like costs |

### `opencode providers`

Manage AI providers and credentials.

**Subcommands:**

| Command | Description |
|---------|-------------|
| `list` / `ls` | List providers and credentials |
| `login [url]` | Log in to a provider |
| `logout` | Log out from a provider |

**Credentials file:** `~/.local/share/opencode/auth.json`

### Other Commands

| Command | Description |
|---------|-------------|
| `opencode acp` | Start ACP (Agent Client Protocol) server |
| `opencode mcp` | Manage MCP servers |
| `opencode agent` | Manage agents |
| `opencode session` | Manage sessions |
| `opencode stats` | Show token usage and cost statistics |
| `opencode export [sessionID]` | Export session data as JSON |
| `opencode import <file>` | Import session data |
| `opencode github` | Manage GitHub agent |
| `opencode pr <number>` | Fetch and checkout a PR branch |
| `opencode upgrade [target]` | Upgrade opencode |
| `opencode debug` | Debugging tools |

## Configuration

### Config File

**Path:** `~/.config/opencode/opencode.json`

**Schema:** `https://opencode.ai/config.json`

**Example:**

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "exa": {
      "enabled": true,
      "type": "remote",
      "url": "https://server.smithery.ai/exa/mcp"
    }
  },
  "permission": {
    "read": "allow",
    "edit": "deny",
    "bash": {
      "npm test*": "allow",
      "rm -rf /": "deny"
    }
  }
}
```

### Permission Keys

| Key | Description |
|-----|-------------|
| `read` | Read files |
| `edit` | Edit/write files |
| `glob` | Glob search |
| `grep` | Text search |
| `list` | List directories |
| `bash` | Execute shell commands |
| `task` | Create subtasks |
| `external_directory` | Read external directories |
| `websearch` | Web search |
| `webfetch` | Fetch web pages |
| `repo_clone` | Clone repositories |
| `repo_overview` | Repository overview |
| `lsp` | LSP tools |
| `skill` | Skill calls |
| `todowrite` | Write todos |
| `question` | Ask questions |

**Values:**
- `"ask"` — Prompt for confirmation (default)
- `"allow"` — Auto-approve
- `"deny"` — Auto-reject
- `{ "pattern": "action" }` — Glob-pattern based rules

### Project-Level Config

opencode reads `opencode.json` from the working directory. This overrides global config for that project.

**Resolution order:**
1. Working directory `opencode.json`
2. Global `~/.config/opencode/opencode.json`

### Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENCODE_SERVER_PASSWORD` | Basic auth password for serve/web |
| `OPENCODE_SERVER_USERNAME` | Basic auth username (default: `opencode`) |
| `OPENCODE_PERMISSION` | Inline JSON permissions config |
| `OPENCODE_ENABLE_EXPERIMENTAL_MODELS` | Enable experimental models |
| `OPENCODE_DISABLE_MODELS_FETCH` | Disable remote models fetching |
| `OPENCODE_MODELS_URL` | Custom models config URL |
| `OPENCODE_DISABLE_AUTOUPDATE` | Disable auto-update |
| `OPENCODE_CLIENT` | Client identifier |

### Auth/Credentials

**File:** `~/.local/share/opencode/auth.json`

**Format:**

```json
{
  "provider-name": {
    "type": "api",
    "key": "sk-..."
  }
}
```

## Headless/Automation Patterns

### Pattern 1: One-shot Scripts

```bash
opencode run "<prompt>" -m provider/model --format json
```

### Pattern 2: Persistent Server

```bash
# Start server
opencode serve --port 4096 --hostname 127.0.0.1

# Connect from another terminal
opencode run "<prompt>" --attach http://localhost:4096 -m provider/model
```

### Pattern 3: With Permission Config

```bash
# Working directory has opencode.json with permissions
opencode run "<prompt>" -m provider/model
```

### Pattern 4: Fallback (No Config)

```bash
opencode run "<prompt>" -m provider/model --dangerously-skip-permissions
```

## CI/Automation Notes

- Use `--format json` for machine-readable output
- Use `--dangerously-skip-permissions` only when no `opencode.json` is available
- Set `OPENCODE_DISABLE_AUTOUPDATE=1` to prevent auto-updates in CI
- Always append `2>&1` to capture stderr
