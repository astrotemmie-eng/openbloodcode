# OpenBloodCode

A Blood-native coding agent project inspired by the architecture and workflows of [OpenCode](https://github.com/anomalyco/opencode).

> Status: early scaffold. This repository is an independent implementation effort, not yet a functional replacement for OpenCode.

## Language

OpenBloodCode is being built in [Blood](https://github.com/anomalyco/blood). Blood is an early-stage language, so APIs and syntax may evolve with the upstream project.

## Getting started

Once the Blood toolchain is installed, try:

```sh
blood run main.blood
```

## Development checks

```sh
blood check
blood test
blood lint
```

## Roadmap

- Establish a minimal Blood-native executable.
- Add configuration and command-line handling.
- Design provider and model interfaces.
- Add tools, sessions, permissions, and project context.
- Build the interactive agent workflow incrementally.

## Inspiration and attribution

OpenBloodCode is an independent project. OpenCode is credited as architectural inspiration; this repository does not claim to be a port of the complete OpenCode codebase.
