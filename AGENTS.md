---
last_updated: "2026-12-25"
update_every: 10d
---

# LangChain BrewPage

Use [tools.py](langchain_brewpage/tools.py) for LangChain tool schemas and error handling, [client.py](langchain_brewpage/client.py) for HTTP and shared owner state, and the [README](README.md) for user-facing examples. Match [tested](tests/test_tools.py) tool names and result shapes.

Concurrent first calls on one client must share a single owner token. Keep requests with an owner token parallel.

For `httpx.RequestError` and `httpx.InvalidURL`, report only the exception class name after `BrewPage request failed: `.

[CI](.github/workflows/ci.yml) also tests the installed wheel with `lowest-direct` and `highest` dependency resolution. Run the locked tests and build from the repository root:
```sh
uv sync --locked --group test
uv run pytest -q
uv build
```

Leave `BREWPAGE_LIVE` unset: the optional live test creates a real publication. Use mock responses for normal checks.

Keep real owner tokens and management links out of logs, fixtures, public output and test failure reports. In the live test, pass the raw receipt directly to `_live_shape`. Keep the offline regression test for leaks in tracebacks with local variables enabled.

Before creating or editing files with `update_every`, read `.claude/freshness.md` once per session and follow it.

Do not tag or publish during setup maintenance.
