# Roadmap

A checked item means implementation exists. Compiler verification is tracked separately in CI.

## Milestone 1 — CLI and configuration

- [x] Blood entry point and generated CLI parsing.
- [x] Help, version, and config commands.
- [x] Typed layered configuration and secret redaction.
- [x] CI workflow for test, check, lint, build, and smoke tests.

## Milestone 2 — Provider integration

- [x] Select and pin an immutable upstream `ai-blood` revision.
- [x] Declare HTTP and TLS dependencies with explicit capabilities/grants.
- [x] Configure provider and model from project configuration.
- [x] Support explicit OpenBloodCode API-key configuration and provider-native environment credentials.
- [x] Make a real text-generation request through the provider library.
- [ ] Add deterministic provider request/response tests in this application.

## Milestone 3 — Agent and project tools

- [x] Connect the provider to a multi-step agent loop.
- [x] Add project-relative UTF-8 file reading.
- [x] Add project-relative UTF-8 file writing.
- [x] Require interactive approval for writes by default.
- [x] Reject absolute paths, parent traversal, `.env`, and `.git` paths.
- [ ] Add canonical-path/symlink containment checks.
- [ ] Add project file listing and repository search.
- [ ] Add patch/diff preview and review before applying edits.
- [ ] Add a fixed, inspectable test/build command runner.

## Milestone 4 — Usable terminal workflow

- [ ] Stream model output incrementally.
- [ ] Support multiline prompts and an interactive chat loop.
- [ ] Add persistent sessions and resume.
- [ ] Add cancellation and graceful shutdown.
- [ ] Show provider usage and errors clearly.

## Milestone 5 — Context and model catalogue

- [x] Add a non-binding rough prompt token estimate.
- [ ] Use model metadata/tokenizers for accurate context budgeting.
- [ ] Add history compaction and session context management.
- [ ] Add provider/model discovery and selection UX.

## Quality gates

1. Pin external dependencies to immutable revisions.
2. Run `blood test`, `blood check`, `blood lint`, and `blood build`.
3. Verify the actual latest CI result before claiming a release-ready build.
4. Never mark a feature complete based only on documentation or unexecuted tests.
