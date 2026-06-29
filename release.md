# Release Notes — cloudmonkey skill v1.0.0

## Changes

### Multi-platform binary support

Downloaded pre-built `cmk` binaries (v6.5.0) from the Apache CloudStack GitHub releases for all supported platforms:

| Binary | Platform |
|--------|----------|
| `bin/cmk.darwin.arm64` | macOS Apple Silicon |
| `bin/cmk.darwin.x86-64` | macOS Intel |
| `bin/cmk.linux.arm64` | Linux ARM64 |
| `bin/cmk.linux.x86-64` | Linux x86-64 |
| `bin/cmk.windows.x86-64.exe` | Windows x86-64 |

### OS/arch auto-detection wrapper

Added `bin/cmk` (Unix shell script) and `bin/cmk.cmd` (Windows batch) as platform-agnostic entry points.

- `bin/cmk` detects the current OS via `uname -s` and architecture via `uname -m` at runtime, then `exec`s the matching binary. Supports macOS (arm64/x86-64) and Linux (aarch64/x86-64).
- `bin/cmk.cmd` delegates directly to `cmk.windows.x86-64.exe` for Windows environments.

### SKILL.md — AI interaction mode

Updated `SKILL.md` with:

- **Binary selection table**: documents which binary corresponds to each platform, and how the wrapper chooses at runtime.
- **Config initialization section**: instructs the AI to set AI-friendly defaults before first use:
  - `display json` — machine-readable output for AI parsing
  - `autocomplete false` — disables interactive tab-completion (not needed for AI use)
  - `asyncblock true` — waits for async CloudStack operations to complete before returning
  - `timeout 1800` — generous timeout for long-running operations
- **JSON parsing guidance**: shows how to combine `cmk` JSON output with `jq` for field extraction.
