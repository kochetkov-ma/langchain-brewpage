---
doc_type: llm
version: "8.1.1"
content_version: "8.1.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
---
# Testing conventions

## Bases and helpers

| Need | Copy from | Trap |
|---|---|---|
| Form of every test | `tests/test_tools.py::test_api_error_becomes_tool_message` | Module-level function, no test class (6 of 6); every `parametrize` names its cases with `ids=` (3 of 3) |
| Tool or client call without network | `tests/test_tools.py::_recording_client` | Passes token and namespace, so `BREWPAGE_OWNER_TOKEN` and `BREWPAGE_NAMESPACE` cannot leak in; `BREWPAGE_BASE_URL` is not isolated |
| Client without an owner token | `tests/test_tools.py::test_concurrent_publications_share_bootstrap_owner_without_serializing_owned_calls` | `monkeypatch.delenv("BREWPAGE_OWNER_TOKEN", raising=False)` first, else the client reads the developer's token |
| API reply and expected receipt | `tests/test_tools.py::_api_reply` | Keeps the key-less `managementLink` on purpose: it proves the tool returns `manageUrl`; pair it with `_result` |
| Multipart body | `tests/test_tools.py::BOUNDARY` | The random boundary is replaced by `B` before the exact comparison |
| Race on the first owner token | `tests/test_tools.py::_ConcurrentOwnerClient` | Barriers force the overlap, no sleeps |
| Change of the hand-over text | `tests/test_tools.py::HANDOFF` | A literal copy of `_HANDOFF`, not an import: change both |

## Do not copy

| Seen in | Why | Instead |
|---|---|---|
| `tests/test_tools.py::test_live_private_markdown_page` | Its assert message dumps the whole live result, so a failure prints a real owner token and management link | Put only the `shape` dict in the message |
