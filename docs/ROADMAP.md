# Roadmap

A checked item means the implementation or design artifact exists. Compiler verification is tracked separately.

## Milestone 1 — CLI foundation

- [x] Minimal Blood entry point.
- [x] Generated argument parsing with `@derive(cli.Command)`.
- [x] Help and version commands.
- [x] Initial parser and command behavior tests.
- [ ] Confirm all tests pass with the pinned toolchain.

## Milestone 2 — Project and configuration

- [x] Pin Blood `0.0.30` and declare the first-party `config` dependency.
- [x] Define typed application configuration.
- [x] Load defaults, optional project TOML, optional dotenv, and allow-listed environment variables.
- [x] Add a safe `config` command that does not print secrets.
- [x] Add local example files and ignore real local config.
- [x] Add GitHub Actions checks for tests, check, lint, build, and CLI smoke tests.
- [ ] Verify CI and fix any compiler or package errors.
- [ ] Add user-level configuration and CLI overrides.

## Milestone 3 — Model providers

- [x] Document a provider-neutral integration boundary.
- [ ] Verify a compatible Blood AI package and its license/version requirements.
- [ ] Define provider-neutral messages, generation results, and streaming.
- [ ] Implement one provider adapter.
- [ ] Add deterministic tests using a stub transport.

## Milestone 4 — Sessions and project context

- [ ] Define session and message models.
- [ ] Persist and restore sessions.
- [ ] Discover project root and collect bounded project context.

## Milestone 5 — Tools and permissions

- [ ] Define a tool contract.
- [ ] Add safe read-only project inspection.
- [ ] Add explicit permission checks for side effects.
- [ ] Test approved and denied operations.

## Milestone 6 — Agent loop and terminal UX

- [ ] Implement a bounded model/tool orchestration loop.
- [ ] Handle cancellation, provider errors, and context limits.
- [ ] Add an interactive terminal workflow.
- [ ] Add end-to-end tests with a deterministic fake provider.

## Quality gates

1. Verify every dependency against the pinned Blood release.
2. Add tests for each feature.
3. Run `blood test`, `blood check`, `blood lint`, and `blood build`.
4. Never mark a feature complete based only on documentation or unexecuted tests.
