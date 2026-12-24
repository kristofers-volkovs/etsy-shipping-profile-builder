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
| Writer | Serialising and writing output files |

No layer reaches into another layer's internals. Lower layers must not call sideways into
sibling layers or upward into the service.

## Composition Root

The entry point is the only place concrete implementations are instantiated. No business
logic lives there. It instantiates every dependency and passes them to the service
constructor, then calls the service's run method.

## Dependency Injection

All external dependencies are injected into the service constructor typed as Protocols.
Cross-layer orchestration belongs in the service, not in individual layers. Pipeline
functions are pure modules imported directly by the service — they are not injected
as protocols because they have no external dependencies.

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

Structured data at service and integration boundaries uses Pydantic models. The
processing layer may use DataFrames internally — the Pydantic-to-DataFrame handoff
is an explicit, named boundary function. The writer boundary receives a DataFrame
and produces output files. Primitive values (record IDs, file paths, pagination
cursors) may cross boundaries where appropriate. The service assembles request DTOs
using builder functions before calling any boundary.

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
