# Design: Knowledge Capture — CLAUDE.md + Agent Docs

**Date**: 2026-03-24
**Project**: etsy-shipping-profile-builder
**Topic**: Capturing reusable structural knowledge for future similar projects

---

## Goal

Create a `CLAUDE.md` and a set of `agent_docs/` files that capture the *structural patterns* of this project — not domain knowledge — so they can guide Claude in future projects that follow the same architecture: third-party API integration → data loading → processing pipeline → CSV output.

---

## Deliverables

```
CLAUDE.md
agent_docs/
  |- building_the_project.md
  |- service_architecture.md
  |- protocol_patterns.md
  |- data_pipeline.md
  |- code_conventions.md
```

---

## CLAUDE.md

**Format**: Lean. Covers WHAT / WHY / HOW. References `agent_docs/`. No style rules, no code snippets, no task-specific guidance.

**Sections**:

1. **Project Overview** — one paragraph describing the category of operation the project performs (e.g. "fetches X from an external API, processes it, and writes results to Y"), the role the external API plays (auth model, request/response shape at a high level), and the form of the output. No domain-specific names — describe the slot to fill in, not the current project's specifics.
2. **Stack** — Python 3.13, uv, pydantic + pydantic-settings, httpx, pandas + numpy, ruff, mypy
3. **Commands** — only `make run` and `make check`
4. **Architecture** — one paragraph describing the layered pattern and `src/` layout, with `file:line` references to key entry points
5. **Agent Docs** — list of `agent_docs/` files with one-line descriptions; instruction to read whichever are relevant before starting work

---

## Agent Docs

### `building_the_project.md`

Covers how to work on the project day-to-day:
- Package manager: `uv` — how to add dependencies, run the project
- `make run` — entry point
- `make check` — runs ruff format → ruff check --fix → mypy (in that order)
- What each tool validates: ruff = formatting + lint, mypy = static types with namespace packages
- How to verify changes are correct before considering work done
- **Configuration**: environment variables are loaded via `python-dotenv` at startup (`load_dotenv()` in entry point); all config is modeled with `pydantic-settings BaseSettings`; field names in the settings class match env var names directly; a `.env.template` documents required vars

### `service_architecture.md`

Describes the layered pattern and how layers connect:

1. **Entry point** (`main.py`) — wires all dependencies, calls the service
2. **Service layer** — orchestrates the full flow: load → call API → process → write; exposes both a single-item method and a batch method that wraps it (iteration handled by an injected `DirIterator`-equivalent)
3. **API client** — wraps the external HTTP API, handles auth and serialization
4. **Data loader** — reads input files into structured domain objects
5. **Processing pipeline** — pure functions that transform data (no I/O)
6. **File writer** — writes output to disk
7. **Filename composer** — dedicated injectable component that constructs output filenames from input identifiers; keeps naming logic separately testable and out of the service and writer

Key principles:
- All dependencies are injected into the service via `__init__`
- The service is the only layer that coordinates across other layers
- No layer reaches into another layer's internals
- **Schema-first boundaries**: every layer boundary uses pydantic models — the loader returns structured models, the API client accepts and returns structured models, and the service assembles request DTOs before calling any boundary. Raw data (dicts, CSV rows) never crosses a boundary.
- **Change-placement guidance**: adding a new external API → new client + protocol in `api/`; adding a new data source → new loader in `data_loaders/`; adding a new output format → new `FileWriter` implementation; adding a new processing step → new pure function in the pipeline module; adding a new config knob → either `Settings` (env-backed) or the injected config object (policy), never inline in the service
- File:line references to each layer in the codebase

### `protocol_patterns.md`

Describes how and why Protocols are used throughout the codebase:

- **Why Protocols** over ABCs: structural subtyping — implementations don't need to import or inherit, reducing coupling
- **Protocol definition style**: boundary-level subpackages (`api/`, `data_loaders/`) use a dedicated `protocols.py` file. Lightweight utility Protocols (`FilenameComposer`, `DirIterator`) co-locate with their implementations in the same file. Both are valid — the distinction is by complexity and reuse potential.
- **Generic Protocols**: `DataLoader[T]` and `FileWriter[T]` use `TypeVar` for type-safe generics
- **Dependency injection wiring**: all Protocols are resolved at `main.py` — concrete implementations are instantiated there and passed into the service
- **Clock pattern**: abstracting `date.today()` behind a `Clock` Protocol makes date-dependent logic testable without mocking builtins
- File:line references to each Protocol definition

### `data_pipeline.md`

Describes the structural pattern for processing data — not the specific transformations (those are domain-specific), but the shape around them:

1. **Raw → DataFrame**: API/loader output is converted into a `pd.DataFrame` with a fixed, known schema. This is the boundary between "domain objects" and "processing logic".
2. **Column key management**: all DataFrame column names are defined as constants in a dict (e.g. `RATES_DF_COLS = {"price": "price", ...}`). Pipeline functions reference these constants, never raw strings. This prevents key errors across the pipeline.
3. **Predicate/callback injection**: pipeline functions accept `Callable` predicates to control filtering or exclusion. Business rules (e.g. which rows to skip) are passed in rather than hardcoded, keeping the pipeline functions reusable and domain logic in the caller.
4. **Packaging & writing**: processed DataFrames are returned from pure pipeline functions and handed to a `FileWriter` by the service layer. No file I/O lives inside pipeline functions.

Key principle: **pipeline functions avoid filesystem/network I/O** and accept explicit injectable seams (e.g. a `Clock` for time, a `Callable` for filtering) rather than hardcoding dependencies. All file I/O is delegated upward to the service.

### `code_conventions.md`

Describes the structural conventions used across the codebase:

- **Pydantic for all data models**: request/response schemas, domain objects, and config all use `pydantic.BaseModel`
- **Config stratification**: configuration comes in two distinct kinds — *runtime config* (`BaseSettings`, env-backed) holds deployment-specific values (credentials, sender details); *processing config* (a plain `BaseModel`, injected into the service) holds policy knobs (price caps, sample limits, override flags). Never collapse both into a single settings object.
- **pydantic-settings for runtime config**: env-driven via `BaseSettings`; `computed_field` for values derived from other fields (e.g. a derived setting that mirrors or transforms another field)
- **Private attributes**: service class fields injected via DI use double-underscore prefix (`self.__client`) to enforce encapsulation
- **Keyword-only arguments**: all function and method parameters use `*` to require keyword arguments, preventing positional argument mistakes
- **Module layout**: grouped concerns live in subpackages (`api/`, `data_loaders/`, `schemas/`, `utils/`). However, top-level modules that don't belong to a named concern — the service, settings, clock, and processing pipeline — live at the `src/` root rather than being forced into a subpackage

---

## Constraints

- Agent docs must be **domain-agnostic** — no references to shipping, carriers, Etsy, or Swotzy
- Content must be written as reusable structural blueprints, not post-mortems of this project
- No code snippets in any file — use `file:line` references instead
- CLAUDE.md must remain lean — if something belongs in an agent doc, it goes there

---

## Success Criteria

- A future Claude starting a new project with this CLAUDE.md can understand the intended architecture without reading any source code
- A future Claude implementing a feature can identify which agent doc(s) to read and follow the patterns without further instruction
- The files are generic enough to copy into a new project and fill in with new domain details
