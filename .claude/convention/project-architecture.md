---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
code_read: "2026-12-22"
update_every: 7d
---
# Project architecture

## Where things live

| Surface | Path | Note |
|---|---|---|
| Environment settings | `langchain_brewpage/client.py::BrewPageClient` | Only `__init__` reads `BREWPAGE_*`: argument, then variable, then default; list a new one in `README.md` |
| Public names | `langchain_brewpage/__init__.py::__all__` | A new tool class goes into the import and `__all__`; the `*Input` schemas stay unexported |
| PyPI page | `README.md` | It is the package `readme`: links must be absolute, and an edit reaches PyPI only with a new release |

## Build, generated code, migrations

| What | Path | Trap |
|---|---|---|
| Version bump | `pyproject.toml` | Same number in `langchain_brewpage/client.py::USER_AGENT`, the install line of `README.md` and `uv.lock`; the release checks only `pyproject.toml` against the tag |
| Release | `.github/workflows/release.yml` | A `v*.*.*` tag publishes to PyPI after approval in the GitHub environment `pypi`. That environment refuses branches: a manual run from a branch skips the tag check and only builds |
| Wheel test on oldest and newest dependencies | `.github/workflows/ci.yml` | Copies only `tests/` and runs inside `range/` to import the wheel, not the source folder: tests may not need other repository files |
| pytest version | `pyproject.toml` | Pinned a second time in `.github/workflows/ci.yml`; change both |
| uv version | `.github/workflows/ci.yml` | Pinned a second time in `.github/workflows/release.yml`; change both |
| Source archive | `pyproject.toml` | The sdist `include` is an allow-list: a new top-level file is left out until listed |

## Deliberate deviations

| Path | Why it stays |
|---|---|
| `pyproject.toml` | `langchain-core` and `httpx` are ranges, not exact pins, so the library installs next to other LangChain packages; `uv.lock` holds the exact versions. Code must work on the lower bounds, CI tests them |
