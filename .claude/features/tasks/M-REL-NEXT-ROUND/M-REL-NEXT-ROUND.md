---
id: M-REL-NEXT-ROUND
title: "Release in the next round: httpx errors as tool messages"
status: todo
priority: P2
owner:
epic:
spec: none
created: 2026-12-23
closed:
note:
---

## Context
Owner's decision: no release now, but it has to be made in the next release round. PyPI still has 0.2.1.

Waits: 45fcc04 (PR #8), in `langchain_brewpage/tools.py` and `README.md`. All four tools return httpx timeouts, connection errors and invalid URLs as a tool message; in 0.2.1 the exception stops the agent run. It matters to everyone who uses the tools from PyPI. Direct callers of `BrewPageClient` see no change.
The three other commits since v0.2.1 only change the Claude setup, which is not in the package.

Before the start, look for newer commits: `git log v0.2.1..origin/main -- langchain_brewpage README.md pyproject.toml`.

Steps, details in `.claude/agents/release-engineer.md`:
1. Raise the patch number: `uv version X.Y.Z`, then by hand `USER_AGENT` in `langchain_brewpage/client.py` and the install line of `README.md`.
2. With `BREWPAGE_LIVE` unset: `uv sync --locked --group test`, `uv run pytest -q`, `uv build`. Merge the pull request and wait for green CI on `main`, both matrix rows.
3. Tag that commit `vX.Y.Z` and push the tag. The `publish` job waits for the owner's approval in the environment `pypi`.
4. Create the GitHub Release by hand, as for 0.2.1; `release.yml` makes none.

## Acceptance
- [ ] S1 `info.version` in https://pypi.org/pypi/langchain-brewpage/json is the new number
- [ ] S2 In a new environment with the version from PyPI, a tool whose request times out returns `BrewPage request failed: <error class>` and does not raise
- [ ] S3 The GitHub Release of the new tag exists

## References
- https://github.com/kochetkov-ma/langchain-brewpage/pull/8
