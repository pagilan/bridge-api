# Architecture

Bridge is organized into four primary layers:

1. **Source layer** — Text, project metadata, and user-facing diagnostics.
2. **Compiler layer** — Lexing, parsing, semantic analysis, intermediate
   representation, validation, and code generation.
3. **Runtime layer** — Execution, effects, resource management, observability,
   and interoperability.
4. **Evaluation layer** — Examples, conformance tests, benchmarks, and AI
   training/evaluation data.

The compiler should expose stable intermediate representations and diagnostics
so tools can inspect each stage. The runtime should provide a narrow execution
contract that can support more than one backend over time.

This document is intentionally a starting point. Concrete module boundaries
and backend choices belong here once the first prototype validates them.
