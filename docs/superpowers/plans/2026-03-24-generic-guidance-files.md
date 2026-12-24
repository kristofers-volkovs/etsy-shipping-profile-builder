# Generic Guidance Files Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write four domain-agnostic guidance files (CLAUDE.md + three agent_docs) that can be dropped into any new project of the shape: fetch from external API → process pipeline → write output files.

**Architecture:** The files are pure markdown documentation with no executable components. Each file covers a distinct concern. They are written to `docs/superpowers/templates/` so they don't overwrite the project's own guidance files and are clearly identifiable as reusable templates.

**Tech Stack:** Markdown only. Verification via grep and manual review against the spec.

---

## File Map

| File | Responsibility | Absorbs from spec |
|------|---------------|-------------------|
| `docs/superpowers/templates/CLAUDE.md` | Entry-point template with placeholders | Spec §CLAUDE.md |
| `docs/superpowers/templates/agent_docs/architecture.md` | Layered DI, composition root, protocols, change guide | Spec §architecture.md (`service_architecture.md` + `protocol_patterns.md`) |
| `docs/superpowers/templates/agent_docs/processing.md` | Pipeline purity, raw→DataFrame boundary, column constants | Spec §processing.md (`data_pipeline.md` + schema usage) |
| `docs/superpowers/templates/agent_docs/conventions.md` | Build commands, pydantic, config, code style rules | Spec §conventions.md (`code_conventions.md` + `building_the_project.md`) |

---

### Task 1: `CLAUDE.md` template

**Files:**
- Create: `docs/superpowers/templates/CLAUDE.md`

- [ ] **Step 1: Write the file**

```markdown
# CLAUDE.md

## Project Overview

<!-- Describe what this project does in 2–4 sentences. What external API does it call?
     What does it do with the data? What output does it produce? -->

## Stack

Python 3.13, uv, pydantic + pydantic-settings, httpx, pandas + numpy, ruff, mypy

## Commands

- `make run` — run the project
- `make check` — format + lint + type-check (must pass before any work is considered done)

## Architecture

The entry point is the composition root — it wires all dependencies and calls the service.
The service is the only layer that coordinates across other layers. All external dependencies
(API client, data loader, file writer, etc.) are injected as Protocols.

## Agent Docs

Read the relevant agent doc(s) before starting any non-trivial work:

- `agent_docs/architecture.md` — layered DI pattern, composition root, protocol placement, change guide
- `agent_docs/processing.md` — pipeline structure, purity rules, raw-to-DataFrame boundary, column constants
- `agent_docs/conventions.md` — build commands, pydantic conventions, config, code style rules
```

- [ ] **Step 2: Verify — no domain-term leakage**

Run:
```bash
grep -iE "swotzy|etsy|shipping|profile|country|rate" docs/superpowers/templates/CLAUDE.md
```
Expected: no output

- [ ] **Step 3: Verify — no file-path or line-number leakage**

Run:
```bash
grep -E "src/[a-z]|:[0-9]+" docs/superpowers/templates/CLAUDE.md
```
Expected: no output

- [ ] **Step 4: Verify all five spec sections are present**

Check for: Project Overview, Stack, Commands, Architecture, Agent Docs.

---

### Task 2: `agent_docs/architecture.md`

**Files:**
- Create: `docs/superpowers/templates/agent_docs/architecture.md`

- [ ] **Step 1: Write the file**

```markdown
# Architecture

## Layers

The system is composed of five layers, each with one responsibility:

| Layer | Responsibility |
|-------|---------------|
| Entry point | Composition root — wires all dependencies, calls the service |
| Service | Cross-layer orchestration — the only layer that coordinates other layers |
| API client | HTTP communication with the external API |
| Data loader | Reading and parsing input data |
| Pipeline | Pure-function transformations on data |

No layer reaches into another layer's internals. Lower layers must not call sideways into
sibling layers or upward into the service.

## Composition Root

The entry point is the only place concrete implementations are instantiated. No business
logic lives there. It instantiates every dependency and passes them to the service
constructor, then calls the service's run method.

## Dependency Injection

All external dependencies are injected into the service constructor typed as Protocols.
Cross-layer orchestration belongs in the service, not in individual layers.

```python
class Service:
    def __init__(
        self,
        *,
        api_client: ApiClientProtocol,
        loader: LoaderProtocol,
        writer: WriterProtocol,
    ) -> None:
        self._api_client = api_client
        self._loader = loader
        self._writer = writer
```

## Schema-First Boundaries

Every layer boundary uses Pydantic models. Raw dicts, file rows, and primitive values
never cross a layer boundary. The service assembles request DTOs using builder functions
before calling any boundary.

## Protocol Placement

- **Boundary-level subpackages** (e.g. `api/`, `data_loaders/`) use a dedicated `protocols.py` file.
- **Lightweight utility Protocols** co-locate with their implementations in the same file.

The distinction is by complexity and reuse potential: if a Protocol is only relevant to one
file's implementation, it lives alongside that implementation.

## Change-Placement Guide

| Change | Where it goes |
|--------|--------------|
| New external API | New client + protocol in `src/api/` |
| New input data source | New loader in `src/data_loaders/` |
| New output format | New `FileWriter` implementation in `src/utils/` |
| New processing step | New pure function in the pipeline module |
| New runtime config knob | `Settings` (env-backed) |
```

- [ ] **Step 2: Verify — no domain-term leakage**

Run:
```bash
grep -iE "swotzy|etsy|shipping|profile|country|rate" docs/superpowers/templates/agent_docs/architecture.md
```
Expected: no output

- [ ] **Step 3: Verify — no file-path or line-number leakage**

Run:
```bash
grep -E "src/[a-z].*\.py|:[0-9]+" docs/superpowers/templates/agent_docs/architecture.md
```
Expected: no output (the change-placement table references `src/api/` etc. as generic structural paths — those are intentional and acceptable)

- [ ] **Step 4: Verify all six spec sections are present**

Check for: Layers, Composition Root, Dependency Injection, Schema-First Boundaries, Protocol Placement, Change-Placement Guide.

---

### Task 3: `agent_docs/processing.md`

**Files:**
- Create: `docs/superpowers/templates/agent_docs/processing.md`

- [ ] **Step 1: Write the file**

```markdown
# Processing

## Overview

The pipeline is a sequence of pure functions. No filesystem or network I/O occurs inside
pipeline functions. All I/O is delegated upward to the service layer. The service calls
pipeline functions in order and hands the final result to the file writer.

## Pipeline Function Purity

Each pipeline function must:

- Be deterministic given the same inputs
- Accept all dependencies as explicit arguments — no global state or hidden inputs
- Perform no logging, file, or network access

Prefer small, focused transforms over monolithic pipeline functions — each should do one thing.

## Reading Raw Data into a DataFrame

This is the boundary between domain objects (Pydantic models) and processing logic (pandas).
A dedicated function converts a list of Pydantic models into a `pd.DataFrame` with a fixed,
known schema.

Injectable seams (e.g. a callable predicate, a Clock abstraction) are passed into this
function rather than hardcoded, keeping business rules out of the conversion logic.

```python
def to_dataframe(
    rows: list[Row],
    *,
    predicate: Callable[[Row], bool],
) -> pd.DataFrame:
    return pd.DataFrame(
        {
            COL_ID: row.id,
            COL_VALUE: row.value,
        }
        for row in rows
        if predicate(row)
    )
```

## Column Key Management

Centralise all schema identifiers (DataFrame column names) as constants in a single
location at the top of the pipeline module. Pipeline functions at every stage reference
these constants, never raw string literals.

```python
COL_ID = "id"
COL_VALUE = "value"
COL_PROCESSED = "processed"
```

This prevents key errors from typos and makes renames a single-location change.
```

- [ ] **Step 2: Verify — no domain-term leakage**

Run:
```bash
grep -iE "swotzy|etsy|shipping|profile|country|rate" docs/superpowers/templates/agent_docs/processing.md
```
Expected: no output

- [ ] **Step 3: Verify — no file-path or line-number leakage**

Run:
```bash
grep -E "src/[a-z].*\.py|:[0-9]+" docs/superpowers/templates/agent_docs/processing.md
```
Expected: no output

- [ ] **Step 4: Verify all four spec sections are present**

Check for: Overview, Pipeline Function Purity, Reading Raw Data into a DataFrame, Column Key Management.

---

### Task 4: `agent_docs/conventions.md`

**Files:**
- Create: `docs/superpowers/templates/agent_docs/conventions.md`

- [ ] **Step 1: Write the file**

```markdown
# Conventions

## Package Manager

The project uses `uv`. To add a dependency: `uv add <package>`. To run a script:
`uv run python <script>`.

## Quality Pipeline

`make check` runs three tools in sequence:

1. `ruff format` — formatting
2. `ruff check --fix` — linting + auto-fix
3. `mypy` — static type checking

All three must pass before any work is considered done.

## Pydantic for All Data Models

Request/response schemas, domain objects, and configuration all use `pydantic.BaseModel`.
Raw dicts and plain dataclasses are not used for structured data.

## Runtime Config

Configuration uses `pydantic-settings BaseSettings`, backed by environment variables.
Field names map directly to env var names. Fields with no default are required and must
be set in a `.env` file. Use `@computed_field` for values derived from other settings fields.

```python
class Settings(BaseSettings):
    api_key: str          # required — must be set in .env
    base_url: str         # required — must be set in .env
    timeout: int = 30     # optional — has a default

    @computed_field
    @property
    def auth_header(self) -> str:
        return f"Bearer {self.api_key}"
```

## Private Attributes

Injected dependencies should be stored as non-public attributes by convention, consistently
across the class. Use a single-underscore prefix:

```python
class Service:
    def __init__(self, *, client: ClientProtocol) -> None:
        self._client = client
```

If a specific codebase uses double-underscore for name mangling (to avoid subclass attribute
collisions), that is a project-level override of this default.

## Keyword-Only Arguments

Prefer keyword-only parameters (declared after `*`) for functions and methods with multiple
arguments. This reduces positional mistakes and makes call sites self-documenting:

```python
def process(*, input: list[Row], config: Config) -> pd.DataFrame: ...
```

## Testing

Prefer unit tests at pure-function and service seams. Mock only boundary Protocols, not
internal implementation details.

## Module Layout

New modules start as single files at the appropriate level in `src/`. A subpackage is
created only when enough related files accumulate to warrant grouping. Modules that don't
belong to any named concern live at the `src/` root rather than being forced into a
subpackage prematurely.
```

- [ ] **Step 2: Verify — no domain-term leakage**

Run:
```bash
grep -iE "swotzy|etsy|shipping|profile|country|rate" docs/superpowers/templates/agent_docs/conventions.md
```
Expected: no output

- [ ] **Step 3: Verify — no file-path or line-number leakage**

Run:
```bash
grep -E "src/[a-z].*\.py|:[0-9]+" docs/superpowers/templates/agent_docs/conventions.md
```
Expected: no output

- [ ] **Step 4: Verify all eight spec sections are present**

Check for: Package Manager, Quality Pipeline, Pydantic for All Data Models, Runtime Config, Private Attributes, Keyword-Only Arguments, Testing, Module Layout.

---

### Task 5: Cross-file consistency check

Verify that terminology, conventions, and attribute style are consistent across all four files.

- [ ] **Step 1: Check layer names are consistent**

Run:
```bash
grep -h "Entry point\|Service\|API client\|Data loader\|Pipeline" \
  docs/superpowers/templates/CLAUDE.md \
  docs/superpowers/templates/agent_docs/architecture.md \
  docs/superpowers/templates/agent_docs/processing.md \
  docs/superpowers/templates/agent_docs/conventions.md
```
Expected: layer names match across files (no file uses "entry-point" vs another using "entry point", etc.)

- [ ] **Step 2: Check attribute convention is consistent**

Run:
```bash
grep -h "_client\|__client\|private attr\|non-public" \
  docs/superpowers/templates/CLAUDE.md \
  docs/superpowers/templates/agent_docs/architecture.md \
  docs/superpowers/templates/agent_docs/processing.md \
  docs/superpowers/templates/agent_docs/conventions.md
```
Expected: only single-underscore convention appears; no `__client` or `__` prefix references.

- [ ] **Step 3: Check command names are consistent**

Run:
```bash
grep -h "make run\|make check\|uv add\|uv run" \
  docs/superpowers/templates/CLAUDE.md \
  docs/superpowers/templates/agent_docs/architecture.md \
  docs/superpowers/templates/agent_docs/processing.md \
  docs/superpowers/templates/agent_docs/conventions.md
```
Expected: command names match exactly between CLAUDE.md and conventions.md.
