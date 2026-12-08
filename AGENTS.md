# AGENTS.md

## Project overview

Bridge is an experimental project for designing a small language, compiler, and
runtime with AI-assisted development and training in mind. The documentation in
`docs/` is the source of truth for the project's direction and constraints.

## Working agreements

- Keep implementation decisions aligned with the vision and design principles.
- Update the relevant document when a change alters architecture, language
  semantics, runtime behavior, or the development roadmap.
- Prefer small, composable modules with focused tests.
- Add a runnable example for user-facing language or runtime features.
- Keep generated artifacts out of source directories unless explicitly needed.

## Repository layout

- `docs/` — project vision, design, architecture, language, runtime, and plans.
- `examples/` — small demonstrations of the language and runtime.
- `compiler/` — compiler implementation and supporting tools.
- `tests/` — unit, integration, and conformance tests.

## Definition of done

A feature is complete when its behavior is documented, covered by appropriate
tests, and demonstrated by an example when it is externally visible.
