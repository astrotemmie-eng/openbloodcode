# Model provider design

## Candidate dependency evaluation

The OpenCode repository currently contains a Blood package named `ai` under `packages/ai-blood`. Its package manifest targets Blood `0.0.30`, uses the first-party `http` package, and exposes provider selection, model catalogues, text generation, streaming, tool loops, and typed errors.

The package README currently documents installation from the OpenCode Git repository's `dev` branch, rather than a separately published immutable release. It also documents capability grants for transitive `http` dependencies and recommends `tls.awslc` for real HTTPS applications. This means the package is a promising candidate, but not yet a safe dependency to pin for OpenBloodCode's first provider milestone: a moving branch is not reproducible, and adding its transport/TLS dependencies expands the capability and build surface.

The package contains an MIT license. If a future dependency is vendored or any source is reused, preserve the applicable copyright and license notice. Prefer consuming a pinned upstream revision over copying implementation code.

## Decision

Do not add the moving `dev` branch as a production dependency yet. First identify an immutable upstream commit or release, verify its manifest and transitive grants against Blood `0.0.30`, and run the package's stub-transport tests. Only then add the provider dependency.

## Internal boundary

OpenBloodCode's application-facing provider boundary should expose:

- **Provider selection:** stable provider and model identifiers.
- **Authentication:** credentials from the runtime environment or secure credential source; never print or commit secrets.
- **Conversation input:** ordered system, user, assistant, and tool messages.
- **Generation result:** assistant text, usage metadata, finish reason, and pending tool calls.
- **Streaming:** incremental events with explicit completion and error states.
- **Errors:** typed categories for authentication, rate limiting, network failures, invalid requests, and provider failures.

These remain design requirements, not implemented Blood types.

## Agent and provider separation

The agent owns conversation policy and tool orchestration. The provider client owns protocol encoding, HTTP transport, streaming decode, retry policy, and provider-specific authentication. Tool execution remains outside the provider client.

## Security requirements

1. Never store API keys in the repository or session transcripts.
2. Redact credentials in diagnostics.
3. Never execute model-requested tools without permission checks.
4. Apply bounded timeouts and retry only errors known to be safe to retry.
5. Keep provider requests and responses testable with deterministic stubs.
6. Use a maintained TLS implementation for real network requests; do not silently disable certificate verification.

## Next implementation step

Select an immutable upstream AI package revision, add the required `http` and TLS dependencies with the minimum capability grants, and compile a stub-transport smoke test before enabling a real network provider.
