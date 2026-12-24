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
Boundary contracts and durable domain models are always Pydantic — not raw dicts or plain
dataclasses. Internal short-lived mappings are fine as plain dicts where they don't cross
a boundary.

## Runtime Config

Configuration uses `pydantic-settings BaseSettings`, backed by environment variables.
Settings are loaded from environment-backed sources; a `.env` file is used in local
development. Field names without defaults are required and must be supplied via the
environment before the process starts. Use `@computed_field` for values derived from
other settings fields.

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
across the class. Use a double-underscore prefix:

```python
class Service:
    def __init__(self, *, client: ClientProtocol) -> None:
        self.__client = client
```

## Keyword-Only Arguments

Prefer keyword-only parameters (declared after `*`) for functions and methods with multiple
arguments. This reduces positional mistakes and makes call sites self-documenting:

```python
def process(*, records: list[Row], config: Config) -> pd.DataFrame: ...
```

## Testing

Prefer unit tests at pure-function and service seams. Mock only boundary Protocols, not
internal implementation details.

## Module Layout

New modules start as single files at the appropriate level in `src/`. A subpackage is
created only when enough related files accumulate to warrant grouping. Modules that don't
belong to any named concern live at the `src/` root rather than being forced into a
subpackage prematurely.
