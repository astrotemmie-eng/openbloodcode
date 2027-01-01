# OpenBloodCode

A Blood-native coding agent project inspired by the architecture and workflows of [OpenCode](https://github.com/anomalyco/opencode).

> Status: early development. OpenBloodCode has a Blood CLI and a first typed configuration command. It is not yet a complete coding agent or a full port of OpenCode.

## Language and toolchain

The project uses [Blood](https://github.com/anomalyco/blood), pinned to `0.0.30` in `package.blood`. The manifest declares Blood's first-party `config` package.

## Getting started

Install Blood, then run:

```sh
blood run main.blood
blood run main.blood help
blood run main.blood version
blood run main.blood config
```

The `config` command reads optional `openbloodcode.toml` and `.env` files, then allow-listed `OPENBLOODCODE_*` environment variables. It prints the effective non-secret settings and only reports whether an API key is configured.

Copy `.env.example` to `.env` for local environment settings. Copy `openbloodcode.example.toml` to `openbloodcode.toml` for project settings. Both local files are ignored by Git. Never commit real API keys.

## Development checks

```sh
blood test
blood check
blood lint
blood build
```

GitHub Actions runs these checks on pushes and pull requests using the pinned project toolchain. The checks have not yet been run locally in this environment; the first CI result is the next verification gate.

## Project structure

- `package.blood` — pinned toolchain and package dependencies.
- `main.blood` — CLI, typed configuration loader, safe config display, and tests.
- `.env.example` — safe environment template.
- `openbloodcode.example.toml` — safe project configuration template.
- `docs/ARCHITECTURE.md` — intended subsystem boundaries.
- `docs/CONFIG-DESIGN.md` — configuration behavior and security policy.
- `docs/PROVIDER-DESIGN.md` — provider-neutral integration boundary.
- `docs/ROADMAP.md` — staged implementation plan.
- `.github/workflows/ci.yml` — automated Blood verification.

## Current capabilities

- [x] Blood-native command parsing.
- [x] `help`, `version`, and `config` commands.
- [x] Layered typed configuration from defaults, optional TOML, optional dotenv, and allow-listed environment variables.
- [x] Secret redaction in the configuration model and CLI output.
- [x] Initial CLI and configuration tests.
- [ ] Verified build and passing CI.
- [ ] Model provider integration, sessions, tools, and agent loop.

## Inspiration and attribution

OpenBloodCode is an independent project. OpenCode is credited as architectural inspiration; this repository does not claim to be a port of the complete OpenCode codebase.
