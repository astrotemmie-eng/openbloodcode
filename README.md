# OpenBloodCode

A Blood-native coding agent project inspired by the architecture and workflows of [OpenCode](https://github.com/anomalyco/opencode).

> Status: early scaffold. The CLI currently has basic help and version commands. It is not yet a functional coding agent or a complete port of OpenCode.

## Language

OpenBloodCode is being built in [Blood](https://github.com/anomalyco/blood). Blood is an early-stage language, so APIs and syntax may evolve with the upstream project.

## Getting started

With the Blood toolchain installed, run:

```sh
blood run main.blood
```

The current CLI supports:

```sh
blood run main.blood help
blood run main.blood version
```

## Development checks

Run these locally after installing Blood:

```sh
blood check
blood test
blood lint
```

## Project structure

- `main.blood` — CLI entry point.
- `docs/ARCHITECTURE.md` — intended subsystem boundaries.
- `docs/ROADMAP.md` — staged implementation plan.

## Roadmap

- [x] Establish a minimal Blood-native executable.
- [x] Add initial help and version CLI commands.
- [ ] Add configuration and command-line parsing.
- [ ] Design provider and model interfaces.
- [ ] Add tools, sessions, permissions, and project context.
- [ ] Build the interactive agent workflow incrementally.

## Inspiration and attribution

OpenBloodCode is an independent project. OpenCode is credited as architectural inspiration; this repository does not claim to be a port of the complete OpenCode codebase.
