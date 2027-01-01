# Roadmap

This roadmap is staged so each milestone can be built and checked independently. A checked item means the implementation or design artifact exists; compiler verification is tracked separately.

## Milestone 1 — CLI foundation

- [x] Minimal Blood entry point.
- [x] Help and version commands.
- [x] Generated argument parsing with `@derive(cli.Command)` and `cli.parse`.
- [x] Initial parser and command behavior tests authored.
- [ ] Run tests, checks, lint, and build with the pinned Blood toolchain.

## Milestone 2 — Project and configuration

- [x] Pin Blood `0.0.30` in `package.blood`.
- [x] Declare the first-party `config` package dependency.
- [x] Evaluate the v0.0.30 configuration API and document the intended loading boundary.
- [ ] Compile and test the dependency against the pinned toolchain.
- [ ] Add typed application configuration.
- [ ] Detect the working directory.
- [ ] Implement layered user/project/dotenv/environment/CLI configuration.
- [ ] Validate configuration and report actionable, secret-safe errors.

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
2. Add tests for new behavior.
3. Run `blood test`, `blood check`, and `blood lint` locally.
4. Run `blood build` before claiming a build is verified.
5. Update this roadmap and the README to match what actually works.
