# Model provider design

## Decision

Do not implement provider-specific HTTP protocols inside the CLI. OpenBloodCode should depend on a separately versioned Blood AI client when its package contract and compatibility are verified. Keep the agent core independent of that client.

The OpenCode repository currently contains a Blood package named `ai` with a public interface for providers, models, text generation, streaming, tool loops, and structured errors. Its package metadata pins the API to Blood `0.0.30`, and the package includes an MIT license. Treat it as a candidate dependency to evaluate, not as code to copy into this repository. Before depending on it, verify the package source, required capabilities, pinned Blood version, and current API against the toolchain used by OpenBloodCode. If any implementation is reused or the package is vendored, preserve the applicable MIT copyright and license notice.

## Internal boundary

The application-facing boundary should eventually expose these concepts:

- **Provider selection:** a stable provider identifier and model identifier.
- **Authentication:** credentials are supplied by the runtime environment or a secure credential source; never print or commit secrets.
- **Conversation input:** ordered system, user, assistant, and tool messages.
- **Generation result:** assistant text, usage metadata, finish reason, and any pending tool calls.
- **Streaming:** incremental events with explicit completion and error states.
- **Errors:** typed categories for authentication, rate limiting, network failures, invalid requests, and provider failures.

These are design requirements, not implemented Blood types yet.

## Agent and provider separation

The agent should own conversation policy and tool orchestration. The provider client should own protocol encoding, HTTP transport, streaming decode, retry policy, and provider-specific authentication. Tool execution must remain outside the provider client.

## Security requirements

1. Never store API keys in the repository or session transcripts.
2. Redact credentials in diagnostics.
3. Do not automatically execute model-requested tools without permission checks.
4. Apply bounded timeouts and retry only errors known to be safe to retry.
5. Keep provider requests and responses testable with deterministic stubs.

## Next implementation step

Create a small adapter only after the exact dependency API is available through the Blood package catalog. Add a compile-checked smoke test using a stub transport before enabling any real network provider.
