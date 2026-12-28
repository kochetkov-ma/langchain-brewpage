---
doc_type: llm
version: "8.6.0"
content_version: "8.6.0"
generated_by: "brewcode:convention-setup"
last_updated: "2026-12-22"
code_read: "2026-12-22"
update_every: 7d
---
# Reference patterns

## Tools

| Work | Copy from | Keep / trap |
|---|---|---|
| New tool | `langchain_brewpage/tools.py::BrewPageCreateKvStoreTool` | Append it at the end of `langchain_brewpage/tools.py::get_tools`: the README and the tests pick tools by position |
| Tool description | `langchain_brewpage/tools.py::_HANDOFF` | Ends all 4 descriptions; it is the only place that tells the agent the management link and owner token are private |
| Errors that reach the agent | `langchain_brewpage/tools.py::_call` | LangChain turns only `ToolException` into a tool message. `_call` converts `BrewPageError`, `OSError`, `ValueError` with their text, and `httpx.RequestError`, `httpx.InvalidURL` with the class name only: httpx text can quote a header value such as the password. `BrewPageClient` itself still raises the httpx errors |

## HTTP client

| Work | Copy from | Keep / trap |
|---|---|---|
| New endpoint | `langchain_brewpage/client.py::create_kv_store` | Go through `_post`, never `_post_request`: `_post` locks the first anonymous call, so parallel first calls end up with one owner token |
| JSON request body | `langchain_brewpage/client.py::_post_request` | Sent as `content=json.dumps(...)`; httpx `json=` writes compact separators and breaks the exact-body tests |
| New optional request option | `langchain_brewpage/client.py::publish_page` | Test `is not None`, not truthiness: `state={}` is a real value (enable defaults) |
| New response field | `langchain_brewpage/client.py::_post_request` | The six-field receipt is fixed; extra fields go behind `include_page_details` and are copied only if present in the reply |
