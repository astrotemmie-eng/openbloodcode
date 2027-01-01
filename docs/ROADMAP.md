# Roadmap

This roadmap is staged so each milestone can be built and checked independently.

## Milestone 1 — CLI foundation

- [x] Minimal Blood entry point.
- [x] Help output and common help flags.
- [x] Version/build information output.
- [ ] Argument parsing and structured command dispatch.
- [ ] CLI tests and a verified local Blood build.

## Milestone 2 — Project and configuration

- [ ] Detect the working directory.
- [ ] Define a small configuration format.
- [ ] Validate configuration and report actionable errors.

## Milestone 3 — Model providers

- [x] Document a provider-neutral integration boundary.
- [ ] Verify a compatible Blood AI package and its license/version requirements.
- [ ] Define provider-neutral message and response types.
- [ ] Add provider configuration without storing secrets.
- [ ] Implement one provider behind the common interface.
- [ ] Add deterministic tests using a stub transport.

## Milestone 4 — Sessions and context

- [ ] Define session and message models.
- [ ] Persist and restore sessions.
- [ ] Collect project context without modifying files.

## Milestone 5 — Tools and permissions

- [ ] Define a tool contract.
- [ ] Add read-only project inspection tools.
- [ ] Add explicit permission checks before side effects.
- [ ] Add tests for denied and approved actions.

## Milestone 6 — Agent loop

- [ ] Implement a bounded model/tool orchestration loop.
- [ ] Handle cancellation, errors, and provider limits.
- [ ] Add a basic interactive terminal workflow.

## Quality gates

For each milestone:

1. Check APIs against the current Blood package catalog and signatures.
2. Add tests for the new behavior.
3. Run `blood test`, `blood check`, and `blood lint` locally.
4. Update this roadmap and the README to match what actually works.
