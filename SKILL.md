---
name: cloudmonkey
description: Manage Apache CloudStack infrastructure using the cloudmonkey (cmk) CLI — list/start/stop/destroy VMs, manage networks, volumes, snapshots, and run any CloudStack API command.
metadata: {"openclaw": {"requires": {"bins": ["cmk"]}, "emoji": "☁️🐵"}}
---

# CloudMonkey (cmk) Skill

You have access to `cmk`, the Apache CloudStack CLI. Use it to manage CloudStack infrastructure by running shell commands.

## Binary selection (OS/arch auto-detection)

The `bin/` directory ships platform-specific binaries. The wrapper script `bin/cmk` selects the correct one automatically:

| OS | Arch | Binary |
|----|------|--------|
| macOS | arm64 (Apple Silicon) | `cmk.darwin.arm64` |
| macOS | x86-64 (Intel) | `cmk.darwin.x86-64` |
| Linux | aarch64 / arm64 | `cmk.linux.arm64` |
| Linux | x86-64 | `cmk.linux.x86-64` |
| Windows | x86-64 | `cmk.windows.x86-64.exe` (via `cmk.cmd`) |

On Unix the wrapper detects `uname -s` and `uname -m` at runtime and `exec`s the right binary. On Windows use `cmk.cmd` instead of `cmk`.

If `cmk` is not in PATH, run it as `<skill-dir>/bin/cmk`.

## Config initialization (AI interaction mode)

Before first use, check if the config exists and set AI-friendly defaults:

```bash
# Check current config
cmk list profiles

# Set output to JSON — required for AI to parse responses
cmk set display json

# Disable interactive autocomplete (not needed for AI use)
cmk set autocomplete false

# Wait for async operations to complete before returning
cmk set asyncblock true

# Set connection timeout (seconds)
cmk set timeout 1800
```

Configure credentials for your CloudStack environment:

```bash
# Using API key/secret (preferred)
cmk set apikey    <your-api-key>
cmk set secretkey <your-secret-key>
cmk set url       http://<host>:8080/client/api

# Or using username/password
cmk set username admin
cmk set password  <password>
cmk set domain    /
cmk set url       http://<host>:8080/client/api
```

Config is written to `~/.cmk/config` (INI format). A correctly initialized config looks like:

```ini
[DEFAULT]
output       = json
asyncblock   = true
timeout      = 1800
verifycert   = true
autocomplete = false
postrequest  = true
profile      = localcloud

[localcloud]
url       = http://localhost:8080/client/api
apikey    = <key>
secretkey = <secret>
```

## Basic usage

```
cmk <verb> <noun> [key=value ...]
```

Common commands:
- `cmk list virtualmachines` — list all VMs
- `cmk list virtualmachines state=Running` — filter by state
- `cmk start virtualmachine id=<uuid>` — start a VM
- `cmk stop virtualmachine id=<uuid>` — stop a VM
- `cmk destroy virtualmachine id=<uuid>` — destroy a VM
- `cmk list zones` — list availability zones
- `cmk list templates templatefilter=featured` — list templates
- `cmk list volumes` — list storage volumes
- `cmk create snapshot volumeid=<uuid>` — snapshot a volume
- `cmk list networks` — list networks
- `cmk list publicipaddresses` — list public IPs

## Profiles

CloudMonkey supports multiple named profiles for different CloudStack environments.

```bash
cmk set profile <name>   # switch active profile
cmk list profiles        # list all profiles
```

## Parsing JSON output

With `display json`, every command returns JSON. Key fields vary by resource type. Always use `cmk list <resource>` first to discover available fields, then filter or extract using `jq` if available:

```bash
cmk list virtualmachines | jq '.virtualmachine[] | {id, name, state}'
```

## Tips

- Always confirm destructive operations (`destroy`, `expunge`) with the user before running.
- Use `cmk list apis` to discover all available CloudStack API commands.
- UUIDs are required for most operations — use `list` commands first to find them.
- Filter results using `key=value` pairs after the command (e.g. `name=myvm`).
- If a command is async, `asyncblock=true` ensures it waits for completion before returning output.
