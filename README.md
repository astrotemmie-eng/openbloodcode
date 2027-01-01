# OpenBloodCode

A Blood-native coding agent project inspired by the architecture and workflows of [OpenCode](https://github.com/anomalyco/opencode).

> Status: early scaffold. The CLI uses Blood's generated command-line parser and has help and version commands. It is not yet a functional coding agent or a complete port of OpenCode.

## Language

OpenBloodCode is being built in [Blood](https://github.com/anomalyco/blood). Blood is an early-stage language, so APIs and syntax may evolve with the upstream project. The current CLI follows the v0.0.30-era `@derive(cli.Command)` / `cli.parse` API.

## Getting started

With the Blood toolchain installed, run:

```sh
blood run main.blood
```

The current CLI supports:

```sh
blood run main.blood
blood run main.blood help
blood run main.blood version
```

The parser also provides standard usage reporting for invalid command-line input.

## Development checks

Run these locally after installing a compatible Blood toolchain:

```sh
blood test
blood check
blood lint
blood build
```

The repository changes have not been run through a local Blood compiler in this environment. Treat the checks above as required verification, not as already passing.

## Project structure

- `main.blood` — CLI entry point, generated argument parser, command dispatch, and initial tests.
- `docs/ARCHITECTURE.md` — intended subsystem boundaries.
- `docs/PROVIDER-DESIGN.md` — provider-neutral integration boundary.
- `docs/ROADMAP.md` — staged implementation plan.

## Roadmap

- [x] Establish a minimal Blood-native executable.
- [x] Add help and version commands.
- [x] Adopt Blood's generated CLI parser and add initial behavior tests.
- [ ] Run and fix the project with a pinned, compatible Blood toolchain.
- [ ] Add configuration and command-line options.
- [ ] Verify a compatible model-provider package and define provider types.
- [ ] Add tools, sessions, permissions, and project context.
- [ ] Build the interactive agent workflow incrementally.

## Inspiration and attribution

OpenBloodCode is an independent project. OpenCode is credited as architectural inspiration; this repository does not claim to be a port of the complete OpenCode codebase.
