# OpenBloodCode

A Blood-native coding agent project inspired by the architecture and workflows of [OpenCode](https://github.com/anomalyco/opencode).

> Status: early scaffold. The CLI uses Blood's generated command-line parser and has help and version commands. It is not yet a functional coding agent or a complete port of OpenCode.

## Language

OpenBloodCode is being built in [Blood](https://github.com/anomalyco/blood). Blood is an early-stage language, so APIs and syntax may evolve with the upstream project. The current CLI follows the v0.0.30-era `@derive(cli.Command)` / `cli.parse` API.

## Getting started

With a compatible Blood toolchain installed, run:

```sh
blood run main.blood
```

The current CLI supports:

```sh
blood run main.blood
blood run main.blood help
blood run main.blood version
```

## Development checks

Run these locally after installing a compatible Blood toolchain:

```sh
blood test
blood check
blood lint
blood build
```

These checks have not been run in this environment because a local Blood compiler is not available. Do not treat the current source as build-verified until they pass.

## Project structure

- `main.blood` — CLI entry point, generated argument parser, command dispatch, and initial tests.
- `docs/ARCHITECTURE.md` — intended subsystem boundaries.
- `docs/CONFIG-DESIGN.md` — evaluated configuration API and intended loading policy.
- `docs/PROVIDER-DESIGN.md` — provider-neutral integration boundary.
- `docs/ROADMAP.md` — staged implementation plan.

## Roadmap

- [x] Establish a minimal Blood-native CLI.
- [x] Adopt Blood's generated CLI parser and author initial behavior tests.
- [x] Evaluate the first-party configuration package and document a secret-safe loading design.
- [ ] Verify the CLI and configuration package with a pinned Blood toolchain.
- [ ] Implement typed configuration loading.
- [ ] Verify and implement a model-provider adapter.
- [ ] Add sessions, project context, tools, and permissions.
- [ ] Build the interactive agent workflow incrementally.

## Inspiration and attribution

OpenBloodCode is an independent project. OpenCode is credited as architectural inspiration; this repository does not claim to be a port of the complete OpenCode codebase.
