# Processing

## Overview

The pipeline is a sequence of pure functions. No filesystem or network I/O occurs inside
pipeline functions. All I/O is delegated upward to the service layer. The service calls
pipeline functions in order and hands the final result to the file writer.

## Processing Contract

- **Input:** a list of Pydantic models (one per input record from the API)
- **Output:** one DataFrame per input record, written to one output file each
- **Granularity:** each input record is processed independently — pipeline functions
  operate on a single record's DataFrame, not on batched or merged DataFrames

## Determinism Rules

Pipeline output must be deterministic across runs on the same input:

- Column order is fixed — define it once and apply it explicitly
- Row order is stable — sort explicitly; do not rely on dict or groupby ordering
- Dtypes are explicit — cast columns to their expected types after transforms
- Nulls are handled intentionally — fill or drop with a documented policy, never silently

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
