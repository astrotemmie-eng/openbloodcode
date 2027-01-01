# Model provider integration

## Dependency

OpenBloodCode uses the `ai` Blood package from OpenCode's `packages/ai-blood` directory. The dependency is pinned to immutable revision `02b2f38ce01d202bf32978b015a0a4a211bf2ca3`, not a moving branch. The upstream package targets Blood 0.0.30 and provides provider selection, credentials, text generation, streaming, tool loops, compaction, and typed errors.

The package is MIT-licensed. Its upstream license remains in the fetched dependency. OpenBloodCode does not claim ownership of that package.

## Transport and capabilities

The root package declares `http` and `tls.awslc`, with explicit grants for the transitive HTTP, scheduler, and TLS dependencies. Production CLI wiring uses `http.Client.Host` and AWS-LC TLS services. Tests use the HTTP stub and fixed clock, avoiding network access.

## Current application flow

1. Read provider, model, base URL, and optional redacted API key from configuration.
2. Construct a provider through `ai.Provider.new` when an OpenBloodCode key is configured, or `ai.Provider.from_env` for provider-native environment variables.
3. Bind the selected model.
4. Run `ai.agent_loop` with the user's prompt and the application's tool definitions.
5. Dispatch file tools outside the provider package; return tool results to the agent loop.

The default provider is `openai`; the default model is `gpt-4.1-mini`. A configured base URL is passed through provider options for compatible endpoints.

## Security requirements

1. Never print, commit, or include API keys in session transcripts.
2. Use `std.Redacted<str>` for explicit credentials.
3. Keep tool execution outside the provider library.
4. Require user approval for file writes by default.
5. Reject unsafe paths and keep file operations relative to the project.
6. Use maintained TLS with certificate verification for HTTPS requests.
7. Do not retry requests unless the provider library classifies the failure as retryable.

## Remaining work

Application-level stub tests, accurate model context metadata, streaming UX, persistent sessions, and broader tools are still pending.
