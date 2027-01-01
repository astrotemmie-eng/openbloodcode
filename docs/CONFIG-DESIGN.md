# Configuration design

## Implemented behavior

The project manifest pins Blood `0.0.30` and declares its first-party `config` package. The v0.0.30 API was checked against the upstream source and documentation.

`main.blood` defines a typed `AppConfig` decoded with `@derive(config.Config)`. The `config` command loads sources in this order:

1. Built-in defaults.
2. Optional `openbloodcode.toml` in the current working directory.
3. Optional `.env` in the current working directory.
4. Explicitly allow-listed `OPENBLOODCODE_*` environment variables.

Later layers override earlier layers. Command-line configuration overrides are not implemented yet.

The supported fields are `provider`, `model`, `base_url`, `api_key`, `working_directory`, and `confirm_tools`. All fields can be set in TOML using their lowercase field names. Environment variables use the `OPENBLOODCODE_` prefix.

## Secrets

The API key is represented as `Option<std.Redacted<str>>`. The CLI never prints its value; it only reports whether a key is configured. `.env` and `openbloodcode.toml` are ignored by Git, and example templates contain no real credentials.

Do not put API keys in committed TOML files. Prefer a local `.env` or process environment variable. Error messages from the first-party config package redact invalid raw values.

## Verification status

Tests cover the configuration decoder and secret redaction, but they have not yet been executed locally. GitHub Actions now runs `blood test`, `blood check`, `blood lint`, `blood build`, and CLI smoke tests. Treat compiler compatibility as unverified until the workflow passes.

## Planned extensions

- User-level configuration path and documented precedence.
- Explicit CLI overrides.
- Better diagnostics for missing or invalid config.
- Provider-specific fields only when a provider adapter exists.
