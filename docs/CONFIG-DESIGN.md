# Configuration design

## Status

The project manifest pins Blood `0.0.30` and declares the first-party `config` package from the same Blood release. The package API below was checked against the upstream `v0.0.30` documentation. It has not yet been compiled or exercised in this repository, so local compatibility remains an open verification gate.

## Intended application schema

Keep the application configuration small and provider-neutral:

- `provider`: optional provider identifier.
- `model`: optional model identifier.
- `base_url`: optional provider endpoint override.
- `api_key`: optional secret, represented by `std.Redacted<str>` and never printed.
- `working_directory`: optional project root override.
- `confirm_tools`: default enabled before side-effecting tools exist.

Do not require credentials merely to run `help` or `version`. Provider-specific fields should be added only with the provider adapter that consumes them.

## Loading and precedence

Use the first-party package's layered `config.Loader` rather than writing a custom TOML or dotenv parser. Its v0.0.30 API supports defaults, TOML files, dotenv files, explicitly selected environment keys, prefixed environment keys, snapshots, and explicit overrides. Later layers win.

Proposed order, from lowest to highest priority:

1. Built-in defaults.
2. Optional user configuration file.
3. Optional project configuration file.
4. Optional dotenv file.
5. Explicitly selected environment variables.
6. Command-line overrides.

Environment access should be allow-listed. Do not import every environment variable into the configuration snapshot. The `@config.Config(env: ...)` attribute selects an alternate key already loaded into the snapshot; it does not read the environment directly.

## Typed decoding and secrets

Decode a typed configuration struct with `@derive(config.Config)`. Required fields should be avoided unless a feature genuinely cannot run without them. Prefer defaults and `Option<T>` for optional settings. Represent credentials with `std.Redacted<str>`. The package documents accumulated errors with key and source origin while redacting invalid values.

## Tests to add with the implementation

- Defaults apply when no file or override is present.
- Project values override user values.
- Explicit environment values override file values.
- CLI overrides have highest priority.
- Missing optional files do not fail startup.
- Invalid values report their key and source without revealing secrets.
- Help and version remain usable without configuration files or credentials.

## Verification gate

Run `blood test`, `blood check`, `blood lint`, and `blood build` with the pinned toolchain. Until those commands pass, the manifest and source changes are not considered compiler-verified.
