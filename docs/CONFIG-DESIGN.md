# Configuration design

## Status

This document records an API evaluation of Blood's first-party `config` package. It is a design decision, not an implemented loader. The upstream package documentation currently describes a pure-Blood configuration core backed by `toml`; file and environment loading require explicit `std.sys.Fs` and `std.sys.Env` capabilities.

Before adding the dependency, pin a Blood toolchain and package release together, then confirm the released package at that tag with `blood pkg info config`, `blood pkg add config --dry-run`, `blood check`, and `blood test`. The package's current development-branch metadata is not by itself proof that the same API is available in every release.

## Intended application schema

The application configuration should remain small and provider-neutral:

- `provider`: provider identifier, optional until a provider is implemented.
- `model`: model identifier, optional until a provider is implemented.
- `base_url`: optional provider endpoint override.
- `api_key`: optional secret, represented by `std.Redacted<str>` and never printed.
- `working_directory`: optional project root override.
- `confirm_tools`: default enabled before side-effecting tools exist.

Do not require credentials merely to run `help` or `version`. Provider-specific fields should be added only with the provider adapter that consumes them.

## Loading and precedence

Use the package's layered `config.Loader` rather than writing a custom TOML or dotenv parser. The documented loader supports defaults, TOML files, dotenv files, explicitly selected environment keys, prefixed environment keys, snapshots, and explicit overrides. Later layers win.

Proposed order, from lowest to highest priority:

1. Built-in defaults.
2. Optional user configuration file.
3. Optional project configuration file.
4. Optional dotenv file.
5. Explicitly selected environment variables.
6. Command-line overrides.

Environment access should be allow-listed. Do not import every environment variable into the configuration snapshot. Secrets must be wrapped in `std.Redacted<str>`, and diagnostics must rely on the package's redacted accumulated errors rather than printing raw values.

## Error handling

Decode a typed configuration struct with `@derive(config.Config)`. Required fields should be avoided unless a feature genuinely cannot run without them. Prefer defaults and `Option<T>` for optional settings. Report accumulated field/source errors with key and origin, never the invalid raw value.

## Tests to add with the implementation

- Defaults apply when no file or override is present.
- Project values override user values.
- Explicit environment values override file values.
- CLI overrides have highest priority.
- Missing optional files do not fail startup.
- Invalid values report their key and source without revealing secrets.
- Help and version remain usable without configuration files or credentials.
