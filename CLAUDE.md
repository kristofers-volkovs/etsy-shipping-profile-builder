# CLAUDE.md

## Project Overview

This project fetches pricing options from an external HTTP API for a set of structured
input records, processes the results through a data pipeline, and writes tabular output
to CSV files — one output file per input record. The external API uses Basic Auth and
returns a list of options, each with a price and delivery estimate. The processing pipeline
averages, filters, and selects from those options according to configurable policy rules.

## Stack

Python 3.13, uv, pydantic + pydantic-settings, httpx, pandas + numpy, ruff, mypy

## Commands

- `make run` — run the project
- `make check` — format + lint + type-check (must pass before any work is considered done)

## Architecture

The codebase follows a layered DI pattern. The entry point (`src/main.py:15`) is the
composition root — it wires all dependencies and calls the service. The service
(`src/swotzy_rate_service.py:34`) is the only layer that coordinates across other layers.
All external dependencies (API client, data loader, file writer, etc.) are injected as
Protocols. Input data lives in `data/` and output is written to `data/` subdirectories.

## Agent Docs

Read the relevant agent doc(s) before starting any non-trivial work:

- `agent_docs/building_the_project.md` — how to run, check, and configure the project
- `agent_docs/service_architecture.md` — layered DI pattern, schema-first boundaries, change-placement guide
- `agent_docs/protocol_patterns.md` — Protocol placement rules, generic Protocols, Clock pattern
- `agent_docs/data_pipeline.md` — Raw→DataFrame, column constants, predicate injection
- `agent_docs/code_conventions.md` — Pydantic, config stratification, private attrs, keyword-only args
