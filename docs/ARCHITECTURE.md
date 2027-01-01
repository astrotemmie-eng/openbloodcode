# Architecture

## Goal

OpenBloodCode aims to become a coding agent implemented natively in Blood. OpenCode is an architectural reference, not a source tree that is being copied wholesale.

## Planned boundaries

The project will grow around small subsystems with explicit responsibilities:

- **CLI** — generated argument parsing, command dispatch, help, version, and user-facing errors.
- **Config** — loading and validating project and user settings.
- **Provider** — model-provider configuration and request/response types.
- **Session** — conversation state, message history, and persistence.
- **Tool** — definitions and execution contracts for tools available to an agent.
- **Permission** — policy checks and user approval for actions with side effects.
- **Agent** — orchestration of model turns, tool calls, and final responses.
- **Project context** — working-directory discovery and repository context.

## Current implementation

Application code currently lives in `main.blood`. It uses Blood's `@derive(cli.Command)` and `cli.parse` interface to parse positional commands, dispatches `help` and `version`, and returns exit code 2 for unknown commands. Initial tests cover parsing, help output, version output, and unknown-command behavior.

The project does not yet implement configuration loading, a model client, session storage, tool execution, permissions, or an agent loop. The tests have been authored against the documented Blood CLI example but have not been run with a local compiler in this environment.

## Design principles

1. Keep the core independent from any one model provider.
2. Make side-effecting tools explicit and permission-checked.
3. Keep session persistence separate from agent orchestration.
4. Verify standard-library and package APIs against the project's pinned Blood toolchain.
5. Add capabilities incrementally with tests and documented behavior.
