# Architecture

## Goal

OpenBloodCode is an independent Blood-native coding agent inspired by OpenCode. It reuses the separately maintained upstream `ai-blood` package for provider protocols rather than copying the OpenCode application.

## Implemented boundaries

- **CLI** — Blood-derived argument parsing and command dispatch.
- **Config** — typed configuration from defaults, optional TOML, optional dotenv, and allow-listed environment variables.
- **Provider** — pinned `ai-blood` package; provider/model selection, authentication, HTTP transport, TLS, typed errors, and model requests.
- **Agent** — multi-step model/tool orchestration through `ai.agent_loop`.
- **Tool** — project-relative UTF-8 file read/write tools.
- **Permission** — write confirmation by default, with a configuration switch for unattended local operation.
- **Context estimate** — rough prompt-size estimate when a provider tokenizer is not exposed.

## Current implementation

The CLI supports `help`, `version`, `config`, and `chat`. The chat command loads provider/model settings, constructs a provider, and starts an agent loop with project file tools. File writes require an interactive `yes` confirmation by default. File tools reject absolute paths, parent-directory traversal, `.env` files, and `.git` metadata.

The provider dependency is pinned to an immutable upstream Git revision. Its manifest targets Blood 0.0.30 and declares HTTP/TLS dependencies with explicit capability grants.

## Known gaps

Persistent sessions, streaming terminal output, repository-wide search, patch/diff review, command/test execution, model catalogue discovery, and stronger canonical-path checks are not yet implemented. The current CLI accepts one quoted prompt argument per invocation.

## Design principles

1. Keep agent policy separate from provider protocol code.
2. Keep credentials redacted and out of transcripts.
3. Require explicit approval for file writes by default.
4. Keep file tools scoped to project-relative paths.
5. Use the provider's context and usage metadata where available; do not impose an arbitrary fixed token cap.
6. Verify each feature with the pinned Blood toolchain and CI.
