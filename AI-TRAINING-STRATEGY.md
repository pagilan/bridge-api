# AI Training Strategy

Bridge should make AI assistance testable and grounded in the same artifacts
used by human developers. Training and evaluation data must describe behavior,
constraints, and evidence—not merely preferred formatting.

## Data sources

- Language examples paired with expected behavior.
- Compiler diagnostics and minimal fixes.
- Runtime traces and execution outcomes.
- Documentation-to-implementation tasks.
- Conformance tests and regression cases.

## Guardrails

- Keep generated data versioned and reproducible.
- Separate training, validation, and test material.
- Record provenance and licensing for imported data.
- Evaluate semantic correctness, safety, and maintainability.
- Never treat model output as a substitute for compiler and runtime checks.
