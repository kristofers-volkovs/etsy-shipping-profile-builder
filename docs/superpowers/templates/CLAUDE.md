# CLAUDE.md

## Project Overview

<!-- Describe what this project does in 2–4 sentences.
     - What external API does it call, and what auth mechanism does it use?
     - What does an "input record" represent?
     - What processing or transformation does it apply to the fetched data?
     - What output does it produce? (e.g. one CSV file per input record) -->

## Stack

Python 3.13, uv, pydantic + pydantic-settings, httpx, pandas + numpy, ruff, mypy

## Commands

- `make run` — run the project
- `make check` — format + lint + type-check (must pass before any work is considered done)

## Architecture

The entry point is the composition root — it wires all dependencies and calls the service.
The service is the only layer that coordinates across other layers. All external dependencies
(API client, data loader, file writer, etc.) are injected as Protocols. The end-to-end
flow is: fetch records from the API → convert to DataFrames → run pure transforms →
write one output file per input record.

## Agent Docs

Read all three agent docs before any non-trivial work:

- `agent_docs/architecture.md` — layered DI pattern, composition root, protocol placement, change guide
- `agent_docs/processing.md` — pipeline structure, purity rules, raw-to-DataFrame boundary, column constants
- `agent_docs/conventions.md` — build commands, pydantic conventions, config, code style rules
