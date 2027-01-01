# OpenBloodCode

A Blood-native coding agent inspired by the architecture and workflows of OpenCode.

## Current status

OpenBloodCode now has a real multi-provider model client, an interactive agent loop, project file-reading and file-writing tools, and a Blood CLI. It is an independent implementation, not a complete source-compatible port of OpenCode.

## Requirements

- Blood `0.0.30`
- Clang 16+ and curl on Linux/macOS (for the Blood toolchain and native TLS dependency)
- An API key for a supported model provider

## Build and run

```sh
blood pkg lock
blood test
blood check
blood lint
blood build main.main
blood run openbloodcode.main -- help
```

The CLI can also be run directly with Blood:

```sh
blood run openbloodcode.main -- chat "Explain this project and suggest the next improvements."
```

## Configure a provider

The default provider is `openai`; the default model is `gpt-4.1-mini`. Configure them with `openbloodcode.toml`, `.env`, or allow-listed environment variables.

Example `openbloodcode.toml`:

```toml
provider = "openai"
model = "gpt-4.1-mini"
confirm_tools = true
```

Example `.env`:

```dotenv
OPENBLOODCODE_API_KEY=your-provider-api-key
OPENBLOODCODE_PROVIDER=openai
OPENBLOODCODE_MODEL=gpt-4.1-mini
```

For providers whose API key is normally exposed through a provider-specific environment variable, the AI library can also load credentials with its standard provider environment mapping. `OPENBLOODCODE_BASE_URL` configures a compatible endpoint where supported.

Copy `.env.example` and `openbloodcode.example.toml` as starting points. Both local files are ignored by Git. Never commit real API keys.

## Agent tools

The agent currently exposes two project tools:

- `read_file` reads UTF-8 text files using relative paths.
- `write_file` creates or replaces UTF-8 text files using relative paths.

File writes require typing `yes` at the terminal by default. Set `confirm_tools = false` only when you intentionally want the agent to write without an interactive approval for each change. The file tools reject absolute paths, parent-directory traversal, `.env` files, and `.git` metadata.

The agent uses a multi-step model/tool loop. Its current tool set is deliberately small; shell execution, repository-wide search, patch/diff review, and persistent sessions remain future work.

## Configuration behavior

The configuration loader reads defaults, optional project TOML, optional dotenv, and allow-listed `OPENBLOODCODE_*` environment variables. Configuration display never prints API key contents.

## Development checks

```sh
blood test
blood check
blood lint
blood build main.main
```

GitHub Actions runs the same checks on pushes and pull requests using the pinned Blood toolchain. Check the latest workflow before treating a change as verified.

## Project structure

- `package.blood` — pinned Blood toolchain and dependencies, including the pinned upstream AI package and HTTPS transport.
- `main.blood` — CLI, typed configuration, provider setup, agent loop, file tools, and tests.
- `.env.example` — safe environment template.
- `openbloodcode.example.toml` — safe project configuration template.
- `docs/` — architecture, provider, configuration, and roadmap notes.
- `.github/workflows/ci.yml` — automated Blood verification.

## Attribution

OpenCode is credited as architectural inspiration and as the upstream source of the separately maintained `ai-blood` dependency. That dependency is pinned to an immutable commit and retains its upstream MIT license. OpenBloodCode itself remains an independent project.
