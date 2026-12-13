# LangChain BrewPage

Use [tools.py](langchain_brewpage/tools.py) for LangChain tool schemas and error handling, [client.py](langchain_brewpage/client.py) for HTTP and shared owner state, and the [README](README.md) for user-facing examples. Keep tool names and result shapes compatible with [the tests](tests/test_tools.py).

From the repository root, follow [CI](.github/workflows/ci.yml):
```sh
uv sync --locked --group test
uv run pytest -q
uv build
```

Leave `BREWPAGE_LIVE` unset: the optional live test creates a real publication. Use mock responses for normal checks. Keep real owner tokens and management links out of logs, fixtures and public output. Do not tag or publish during setup maintenance.
