# Architecture

## Goal

OpenBloodCode aims to become a coding agent implemented natively in Blood. OpenCode is an architectural reference, not a source tree that is being copied wholesale.

## Planned boundaries

The project will grow around small subsystems with explicit responsibilities:

- **CLI** — command-line entry point, help, version, and user-facing errors.
- **Config** — loading and validating project and user settings.
- **Provider** — model-provider configuration and request/response types.
- **Session** — conversation state, message history, and persistence.
- **Tool** — definitions and execution contracts for tools available to an agent.
- **Permission** — policy checks and user approval for actions with side effects.
- **Agent** — orchestration of model turns, tool calls, and final responses.
- **Project context** — working-directory discovery and repository context.

These are target boundaries, not implemented modules yet.

## Current implementation

At this stage, only `main.blood` exists as application code. It provides a minimal CLI with help and version commands. There is no model client, session store, tool execution, or agent loop yet.

## Design principles

1. Keep the core independent from any one model provider.
2. Make side-effecting tools explicit and permission-checked.
3. Keep session persistence separate from agent orchestration.
4. Prefer small Blood modules and standard-library/package APIs verified against the installed Blood toolchain.
5. Add capabilities incrementally with tests and documented behavior.
