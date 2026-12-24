# Design: Generic Project Guidance Files

**Date**: 2026-03-24
**Branch**: main

## Goal

Extract the structure, architecture, patterns, and conventions from this project into a set of
generic, domain-agnostic guidance files that can be dropped into any new project of the same
general shape (fetch from external API → process pipeline → write output files).

Files contain no project-specific references, no file paths, and no line numbers. Inline code
snippets are permitted where they communicate a pattern more clearly than prose.

---

## File Set

```text
CLAUDE.md
agent_docs/
  architecture.md
  processing.md
  conventions.md
```

`CLAUDE.md` is the entry point. It is the first file an agent reads. The three agent docs
consolidate the existing five:

| New file | Absorbs |
| --- | --- |
| `architecture.md` | `service_architecture.md` + `protocol_patterns.md` |
| `processing.md` | `data_pipeline.md` + schema usage from conventions |
| `conventions.md` | `code_conventions.md` + `building_the_project.md` |

---

## Content Plan

### `CLAUDE.md`

A short template file. Sections:

- **Project Overview** — placeholder; describes what the project does in 2–4 sentences
- **Stack** — Python 3.13, uv, pydantic + pydantic-settings, httpx, pandas + numpy, ruff, mypy
- **Commands** — `make run`, `make check`
- **Architecture** — 2–3 sentence summary of the layered DI pattern
- **Agent Docs** — index pointing to all three agent docs with one-line descriptions

---

### `architecture.md`

Describes how the system is structured and wired.

1. **Layers** — The layered DI model, each with one responsibility. Layers in order:
   entry point, service, API client, data loader, processing pipeline. No layer reaches
   into another layer's internals.

2. **Composition Root** — The entry point is the only place concrete implementations are
   instantiated. No business logic lives there. It wires all dependencies and calls the service.

3. **Dependency Injection** — All external dependencies are injected into the service
   constructor typed as Protocols. The service is the only layer that coordinates across other
   layers. Cross-layer orchestration belongs in the service, not in the individual layers.
   Lower layers must not call sideways into sibling layers or upward into the service.

4. **Schema-First Boundaries** — Every layer boundary uses Pydantic models. Raw dicts,
   file rows, and primitive values never cross a layer boundary. The service assembles request
   DTOs using builder functions before calling any boundary.

5. **Protocol Placement** — Boundary-level subpackages (e.g. `api/`, `data_loaders/`) use a
   dedicated `protocols.py` file. Lightweight utility Protocols co-locate with their
   implementations in the same file. The distinction is by complexity and reuse potential.

6. **Change-Placement Guide** — A generic table:

   | Change                    | Where it goes                                      |
   |---------------------------|----------------------------------------------------|
   | New external API          | New client + protocol in `src/api/`                |
   | New input data source     | New loader in `src/data_loaders/`                  |
   | New output format         | New `FileWriter` implementation in `src/utils/`    |
   | New processing step       | New pure function in the pipeline module           |
   | New runtime config knob   | `Settings` (env-backed)                            |

---

### `processing.md`

Describes how data flows through the pipeline.

1. **Overview** — The pipeline is a sequence of pure functions. No filesystem or network I/O
   occurs inside pipeline functions. All I/O is delegated upward to the service layer. The
   service calls pipeline functions in order and hands the final result to the file writer.

2. **Pipeline Function Purity** — Each pipeline function must be deterministic given the same
   inputs, accept all dependencies as explicit arguments (no global state or hidden inputs), and
   perform no logging, file, or network access. Prefer small, focused transforms over monolithic
   pipeline functions — each should do one thing.

3. **Reading Raw Data into a DataFrame** — This is the boundary between domain objects
   (Pydantic models) and processing logic (pandas). A dedicated function converts a list of
   Pydantic models into a `pd.DataFrame` with a fixed, known schema. Injectable seams
   (e.g. a callable predicate, a Clock abstraction) are passed into this function rather than
   hardcoded, keeping business rules out of the conversion logic.

4. **Column Key Management** — Centralise all schema identifiers (e.g. DataFrame column names)
   as constants in a single location at the top of the pipeline module. Pipeline functions at
   every stage reference these constants, never raw string literals. This prevents key errors
   from typos and makes renames a single-location change.

---

### `conventions.md`

Describes how the project is built and how code is written.

1. **Package Manager** — The project uses `uv`. To add a dependency: `uv add <package>`.
   To run a script: `uv run python <script>`.

2. **Quality Pipeline** — `make check` runs three tools in sequence: `ruff format` (formatting),
   `ruff check --fix` (linting + auto-fix), `mypy` (static type checking). All three must pass
   before any work is considered done.

3. **Pydantic for All Data Models** — Request/response schemas, domain objects, and
   configuration all use `pydantic.BaseModel`. Raw dicts and plain dataclasses are not used
   for structured data.

4. **Runtime Config** — Configuration uses `pydantic-settings BaseSettings`, backed by
   environment variables. Field names map directly to env var names. Fields with no default
   are required and must be set in a `.env` file. Use `@computed_field` for values derived
   from other settings fields.

5. **Private Attributes** — Dependencies injected via DI should be stored as private
   attributes, consistently across the service class, to prevent accidental access from outside.

6. **Keyword-Only Arguments** — Prefer keyword-only parameters (declared after `*`) for
   functions and methods with multiple arguments. This reduces positional mistakes and makes
   call sites self-documenting. Example:

   ```python
   def process(*, input: list[Row], config: Config) -> pd.DataFrame: ...
   ```

7. **Testing** — Prefer unit tests at pure-function and service seams. Mock only boundary
   Protocols, not internal implementation details.

8. **Module Layout** — New modules start as single files at the appropriate level in `src/`.
   A subpackage is created only when enough related files accumulate to warrant grouping.
   Modules that don't belong to any named concern (the service, settings, pipeline) live at
   the `src/` root rather than being forced into a subpackage prematurely.

---

## Out of Scope

- No project skeleton or starter code (file structure only, no scaffolding)
- No references to specific filenames, line numbers, or project-domain concepts
- No full pipeline stage breakdown (beyond raw-data-to-DataFrame boundary and purity rules)
- No Clock pattern documentation
- No generic Protocol or TypeVar documentation
- No policy config (BaseModel-with-defaults) documentation
