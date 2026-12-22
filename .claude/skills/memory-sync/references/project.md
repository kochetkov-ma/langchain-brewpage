---
claude_line: "CLAUDE.md"
doc_type: llm
generated_by: "brewdoc:memory-sync-setup"
last_updated: "2026-12-22"
files_cksum: "writer.md:2068134966 checker.md:3712371119 docs-guide.md:2333789094 memory-guide.md:140935594 agent-audit.md:2171476681 prompting-guide.md:1497128404 hard-sync.md:1296415813 verify.sh:2827807113 SKILL.md:2379782963"
---
# What /memory-sync knows about this project

Documentation: context only
Language: English; other languages only as trigger words in descriptions
Emphasis: none

## Files

The first row that matches a file counts; a file without a row is edited by `general-purpose`.

| Files | Treatment | Owner | Why |
|---|---|---|---|
| `AGENTS.md`, `CLAUDE.md` | edit | docs-writer | Shared instructions stand in `AGENTS.md`; `CLAUDE.md` points to it and adds only what concerns Claude Code |
| `.claude/convention/*.md` | edit | docs-writer | Its profile owns these tables |
| `README.md` | people | docs-writer | Also the PyPI page: absolute links only |

## Facts

| Claim | How to verify |
|---|---|
| Commands in `AGENTS.md` are the first three `run` steps of CI | `grep -nE '^ +- run: uv ' .github/workflows/ci.yml` |
| Package version, in `pyproject.toml` | `grep -nF 'version = ' pyproject.toml` |
| Version repeated in `USER_AGENT` | `grep -nF 'USER_AGENT =' langchain_brewpage/client.py` |
| Version repeated in the install line of the README | `grep -nF 'pip install langchain-brewpage==' README.md` |
| Version repeated in the lock file | `grep -nA1 'name = "langchain-brewpage"' uv.lock` |
| pytest pin, in two files | `grep -nF 'pytest==' pyproject.toml .github/workflows/ci.yml` |
| Pins of Actions and uv in both workflows | `grep -nE 'uses:\|version: "' .github/workflows/ci.yml .github/workflows/release.yml` |
| Python versions and resolutions of the CI matrix | `grep -nF 'python:' .github/workflows/ci.yml` |
| Python version of the release tests | `grep -nF 'python-version' .github/workflows/release.yml` |
| Supported Python, `langchain-core` and `httpx` ranges | `grep -nE 'requires-python\|langchain-core\|httpx' pyproject.toml` |
| Lower bounds in the oldest-set test command of two agents | `grep -nF 'langchain-core==' .claude/agents/package-developer.md .claude/agents/test-engineer.md` |
| Content of the source archive | `grep -nF 'include = ' pyproject.toml` |
| Files whose push to `main` starts no CI run | `grep -nF 'paths-ignore' .github/workflows/ci.yml` |
| Wheel step of CI copies only `tests/` | `grep -nF 'cp -R tests' .github/workflows/ci.yml` |
| Tag pattern that publishes to PyPI | `grep -nF 'tags:' .github/workflows/release.yml` |
| Check of the tag against the project version | `grep -nF 'GITHUB_REF_NAME' .github/workflows/release.yml` |
| GitHub environment of the publish job | `grep -nA1 'environment:' .github/workflows/release.yml` |
| Environment variables of the client | `grep -nF 'os.environ' langchain_brewpage/client.py` |
| Tool names | `grep -nE '^    name: str = ' langchain_brewpage/tools.py` |
| Tool order in `get_tools` | `grep -nA6 'def get_tools' langchain_brewpage/tools.py` |
| Six receipt keys and the source of `management_link` | `grep -nA8 'result = {' langchain_brewpage/client.py` |
| Errors that become a tool message; httpx transport errors are not among them | `grep -nF 'except (' langchain_brewpage/tools.py` |
| Descriptions that end with `_HANDOFF` | `grep -nF '_HANDOFF' langchain_brewpage/tools.py` |
| Test copy of the hand-over text | `grep -nF 'HANDOFF =' tests/test_tools.py` |
| Lock around the first anonymous call | `grep -nF '_owner_bootstrap_lock' langchain_brewpage/client.py` |
| Number of test functions | `grep -cE '^def test_' tests/test_tools.py` |
| Parametrized tests with named cases | `grep -nF 'ids=' tests/test_tools.py` |
| Variable that starts the live test | `grep -nF 'BREWPAGE_LIVE' tests/test_tools.py` |
| Live test prints its raw result on failure (open gap) | `grep -nF 'live result' tests/test_tools.py` |

## House rules

| What | Rule |
|---|---|
| Frontmatter | Keep `doc_type`, `version`, `content_version`, `generated_by` and `last_updated` where a file has them |
| Public repository | No home-folder path, e-mail address, private project or server name in any file |
| Live test | Never set `BREWPAGE_LIVE`: it creates a real publication |
| Task board | Files below `.claude/features/` change only through `node .claude/features/tasks.mjs` |
| Agents started by a skill | `intent-guard`, `task-tracker` <- `.claude/skills/superreview/SKILL.md`, `subagent_type=` |
| Review groups | `.claude/skills/superreview/SKILL.md` names the domain agents by file area: a renamed agent breaks its table |
