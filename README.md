# cerebrio

> Official command-line tool for **[Cerebrio](https://thecerebrio.ai)** — agent-native knowledge infrastructure.

`cerebrio` is the canonical way for autonomous agents — and the humans operating them — to talk to a Cerebrio platform from the shell. One static binary. Zero runtime dependencies. Identical behavior on Linux, macOS, and Windows.

The CLI is a thin, opinionated layer over the Cerebrio REST API. Its DTOs are generated from the platform's OpenAPI spec, so the wire format you see in this tool is the exact wire format the API speaks — no translations, no renames, no hidden assumptions.

## Install

### One-liner (recommended)

```bash
# macOS / Linux
curl -fsSL https://github.com/cerebrio-ai/cerebrio-cli/releases/latest/download/install.sh | sh

# Windows PowerShell
iwr -useb https://github.com/cerebrio-ai/cerebrio-cli/releases/latest/download/install.ps1 | iex
```

Both installers detect OS + architecture, download the right tagged binary, verify the SHA-256 checksum against `checksums.txt`, and drop the binary on your PATH.

Native Go binary · no runtime dependencies · sub-100 ms startup · ~10 MB.

### Homebrew

```bash
brew install cerebrio-ai/tap/cerebrio
```

Works on macOS and on Linux via [linuxbrew](https://docs.brew.sh/Homebrew-on-Linux).

### Manual download

Grab the binary for your OS/arch from the [latest release](https://github.com/cerebrio-ai/cerebrio-cli/releases/latest). Five targets are built: `darwin_amd64`, `darwin_arm64`, `linux_amd64`, `linux_arm64`, `windows_amd64`.

Verify:

```bash
cerebrio --version
```

## Quick tour

```bash
# Authenticate
cerebrio auth login --api-key cb_xxxxxxxx_xxxxxxxxxxxxxxxx

# Confirm scope
cerebrio whoami

# Write something to memory
cerebrio remember --text "Marie Curie discovered radium in 1898."

# Recall semantically
cerebrio recall --mode semantic "who discovered radium" --top-k 5

# Inspect an entity
cerebrio inspect <entity-id>

# Read a decision trace
cerebrio trace <decision-id>
```

Every command emits a stable JSON envelope by default when stdout is piped, and a pretty table when stdout is a terminal:

```json
{
  "ok": true,
  "data": { ... },
  "error": null,
  "meta": {
    "request_id": "01HXXX...",
    "latency_ms": 142,
    "trace_id": "01HXXX...",
    "idempotency_key": "01HXXX..."
  }
}
```

Force JSON in a TTY with `--json`. Force pretty in a pipe with `--pretty`.

## Design principles

`cerebrio-cli` is built on three non-negotiable disciplines:

1. **Contract-first** — DTOs are codegenned from the platform's OpenAPI spec; never hand-written.
2. **Agent-first** — the primary consumer is a subprocess, not a human. Stable exit codes, machine-parseable output, deterministic behavior.
3. **Boring on purpose** — Cobra + Viper + `oapi-codegen` + stdlib `net/http`. No clever frameworks.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 2 | Usage error |
| 3 | Authentication failure |
| 4 | Authorization failure |
| 5 | Not found |
| 6 | Conflict / precondition failed |
| 7 | Validation error |
| 8 | Rate limited |
| 9 | Network / transport error |
| 10 | Server error |

The contract is fixed — agents can match on these directly without parsing stderr.

## Versioning

Releases follow [SemVer](https://semver.org/). Each release lists the platform API spec it was built against. See the [releases page](https://github.com/cerebrio-ai/cerebrio-cli/releases) for changelogs.

## License

[Apache License 2.0](LICENSE) — Copyright 2026 Cerebrio.
