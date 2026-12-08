# Design Principles

1. **Clarity over cleverness** — Prefer explicit concepts and predictable
   behavior.
2. **Semantics before syntax** — Define what programs mean before optimizing how
   they are written.
3. **Inspectable by default** — Preserve source locations, intermediate forms,
   diagnostics, and runtime state where practical.
4. **Small trusted core** — Keep the foundational compiler and runtime simple;
   move policy and convenience to replaceable layers.
5. **Deterministic when possible** — Make builds, tests, and execution
   reproducible unless nondeterminism is intentional and visible.
6. **AI-compatible, human-first** — Structure information so models can use it,
   while keeping the language and tooling comfortable for people.
7. **Evidence-driven evolution** — Let examples, benchmarks, and tests guide
   design changes.
