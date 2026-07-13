# copier-python-pipeline

[Copier](https://copier.readthedocs.io) template for Python corpus/data pipeline projects.
Generates a uv/ruff project with an ingest → process → emit pipeline convention,
optional Hebrew text normalization helpers (nikud stripping, NFC), optional Typer CLI,
and a passing pytest suite.

## Usage

```bash
uv tool install copier   # or: pipx install copier
copier copy gh:Schulman-Coaching/copier-python-pipeline my-new-project
```

Re-sync an existing project after the template evolves:

```bash
cd my-new-project && copier update
```

## Questions asked

- project name, description
- `hebrew_text` — include Hebrew normalization helpers (default: yes)
- `cli_tool` — expose a Typer CLI entry point (default: yes)
