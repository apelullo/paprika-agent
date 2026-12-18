# CLAUDE.md

This file is the shared conventions reference for all actors working on this
repository: Claude Code (claude.ai/code) and **the designer** (Claude in the
paprika-agent Claude project: design, teaching and documentation). Records from pass
20261006 and earlier call the designer "the chat" or "the project chat", and call a
session "a chat". It opens with the session-start block, then carries the ownership
matrix, the file-class table, the scratchpad protocol, and the pointer to the
procedures (`docs/SOP.md`). Read it at session start.

## Session start (all actors)

The seed prompt for a new designer session is one line: *"Read CLAUDE.md in
~/dev/paprika-agent and execute its session-start actions."* Claude Code reads this
file automatically. The actions are `docs/SOP.md` section 2, in order: read the date
from the machine; determine the pass identifier; sweep `docs/_inbox/`; create your
scratchpad; read the sources. Each actor resumes a pass in the same session until it
is closed (SOP section 1).

## Running the server

```bash
uv run python server.py
```

Dependencies are managed with `uv`. To install them:

```bash
uv sync
```

## Running tests

```bash
uv run pytest tests/ -v                 # everything, including live tests
uv run pytest tests/ -v -m "not live"   # what CI runs
```

Unit tests live in `tests/test_server.py` (tools, the Paprika client, the
`create_server` factory), `tests/test_config.py` (`ServerConfig.from_env`), and
`tests/test_auth.py` (`DeviceTokenVerifier`); they need no credentials or network
access. `tests/integration/` holds in-process HTTP tests (marker `integration`,
run in CI) that drive the ASGI app through Starlette's `TestClient`. Tests that
need a socket or real credentials take the `live` marker and are excluded in CI.
Markers are strict (`strict_markers = true` in `pyproject.toml`): register a new
marker there before using it.

## CI

GitHub Actions runs the test suite, excluding `live`-marked tests, on every push
and PR to `master` (`.github/workflows/ci.yml`). Check the Actions tab for results.

## CI Notes

CI status is reported automatically after each `git push` by the
PostToolUse hook in `.claude/settings.json` — no manual polling needed.

**Do not put command-content patterns in the hook's `matcher` field.**
`matcher` filters on *tool name* only (`"Bash"`); content filtering goes
in the handler's `if` field, which uses permission-rule syntax
(`"Bash(git push*)"`) and is evaluated against each subcommand, so a
compound `git add && git commit && git push` matches. A `matcher` of
`"Bash(*git push*)"` silently never fires — this was misdiagnosed as
upstream issue #55889 (stale-closed, not planned) from 2026-06-01 until
2026-07-21. Settings changes take effect without a session restart.

**`if` alone over-fires.** A pattern more specific than a bare command
name also runs the hook on any command containing `$VAR`, `$()`, or
backticks (documented conservative fallback). The hook therefore opens
with a `python3` gate that reads its stdin payload and exits silently
unless `tool_input.command` really contains `git push`. Keep both: `if`
is the cheap prefilter, the gate is authoritative.

## Changelog

Run `uv run git-cliff --output CHANGELOG.md` to regenerate the changelog
from commit history.

**Stage completion release workflow:**
```bash
uv run git-cliff --output CHANGELOG.md
git add CHANGELOG.md && git commit -m "chore: update changelog for vX.Y.Z"
git push
gh release create vX.Y.Z --title "vX.Y.Z — Title" --notes "Release notes."
```
Run `gh release create` last — it creates the git tag at HEAD immediately;
running it before all commits are in tags the wrong commit.

## Architecture

The codebase is four modules:

- `server.py` — MCP layer only: `load_dotenv()`, the four tools as plain module-level `async def`s, the `create_server(config)` factory, the `_run_kwargs(config)` adapter, and the `__main__` entry point (which resolves `ServerConfig.from_env(os.environ)` and calls `create_server(config).run(**_run_kwargs(config))`). **`create_server` is the composition root:** it builds `FastMCP("Paprika", auth=...)` (a `DeviceTokenVerifier` in http mode, `None` in stdio), registers the tools with `mcp.tool(fn)`, and adds `GET /health`, all at construction; nothing is mutated afterwards, and importing `server` builds no server. Imports `os`, `typing`, `dotenv`, `fastmcp`, `starlette` (request/response types for `/health`), `auth`, `config`, and `paprika_client` — no `httpx`/`asyncio`, so the MCP layer knows nothing about the Paprika HTTP API. **`_run_kwargs` omits host/port entirely in stdio mode** — `run()` forwards `**kwargs` to `run_stdio_async()`, which raises `TypeError` on unexpected keywords, so omission is required rather than stylistic. **`/health` is unauthenticated by construction** — FastMCP wraps only the MCP route in `RequireAuthMiddleware` and adds custom routes outside it; `tests/integration/test_health_http.py` guards that bypass.
- `config.py` — env-driven server config: frozen `ServerConfig` dataclass + `ServerConfig.from_env(env)`. Transport selection is value-authoritative (`MCP_TRANSPORT` unset → stdio; set → validated; unknown → `ValueError`). Host, port, and key resolution and validation are scoped to the `http` branch only, in that order — stdio never inspects `MCP_HOST`/`MCP_PORT`/`MCP_API_KEY_*`. `MCP_HOST` must be an IP literal and not bind-all. Every `MCP_API_KEY_<DEVICE>` becomes a frozen `DeviceKey(device, token)` in `ServerConfig.api_keys` (sorted by device; `token` excluded from `repr`); zero keys, an empty suffix, an empty or non-ASCII token, or a token shared by two devices raises `ValueError`. Framework-free. `from_env` operates solely on the injected mapping, never `os.environ`. See `.env.example` for the full env-var contract.
- `auth.py` — `DeviceTokenVerifier(TokenVerifier)`, the adapter between `DeviceKey`s and FastMCP's auth layer: its async `verify_token` compares the presented token with each configured token as UTF-8 bytes via `hmac.compare_digest` and returns `AccessToken(client_id=<device>)` on a match, else `None`. FastMCP's `RequireAuthMiddleware` issues the 401; this module only decides.
- `paprika_client.py` — the Paprika API client: authentication, the in-memory cache, recipe fetching, input validation, and sync orchestration (`sync()` → `SyncResult`).

Paprika authentication uses email/password credentials from `.env` (`PAPRIKA_EMAIL`, `PAPRIKA_PASSWORD`), exchanged for a bearer token on each cold start via `paprika_client.get_token()`. Client authentication (http mode only) uses per-device bearer tokens from `MCP_API_KEY_<DEVICE>`, verified by `auth.py`.

### Caching strategy

All recipes are fetched eagerly on first tool call via `paprika_client._populate_cache()`, a no-op if the cache is already warm. Three module-level structures live in `paprika_client`:

- `_recipe_cache` — uid → full recipe dict
- `_name_index` — lowercase name → uid (for O(1) name lookups)
- `_cache_populated` — bool flag; separates "never populated" from "populated but empty" (fixes zero-recipe account re-fetch bug)

Read tools call `await paprika_client._populate_cache()` first and read from these dicts rather than making their own API calls. **All cache mutation lives in `paprika_client`:** `_populate_cache()` and `sync()` are the only writers of `_cache_populated`, so `server.py` never touches it — the cache-reset invariant (clearing `_recipe_cache`/`_name_index` also resets `_cache_populated`) is enforced structurally, not by a convention callers must remember. `sync_recipes` is now a thin MCP wrapper: it validates input, delegates to `paprika_client.sync()` (which returns a `SyncResult`), and formats the result; it does not call `_populate_cache()` itself.

### Adding a new tool

Write a plain module-level `async def` in `server.py` (no decorator) and add it to the tuple `create_server` registers with `mcp.tool(fn)`; update the tool-name guard test in `tests/test_server.py`. Tests call the function directly. Tools that need recipe data should call `await paprika_client._populate_cache()` and read from `paprika_client._recipe_cache` / `paprika_client._name_index`. Tools that accept string parameters should call `paprika_client._validate_input_string(value, param, tool)` immediately — raises `ValueError` for empty/whitespace-only or oversized inputs (`MAX_QUERY_LENGTH = 200`). Reference moved names via the `paprika_client.` prefix (module import), never `from paprika_client import …` for cache state or patched helpers — tests monkeypatch them on the module.

## Planning

`project_development_plan.md` in the repo root is Claude Code's operational
memory. Update it when:
- A milestone is completed
- A new tool or feature is added
- Architecture decisions change
- Tooling is added or modified

`docs/` contains human-facing planning, learning, and process documents:
- `docs/SUMMARY.md`: chronological learning and development log
- `docs/LEARNING_PLAN.md`: sequenced learning goals by stage
- `docs/DEV_PLAN.md`: sequenced feature roadmap by stage
- `docs/SOP.md`: procedures (pass identity, session start, capture, close, archive, pass cadence and the learning close)
- `docs/stages/STAGE_0N.md`: living per-stage implementation plans
- `docs/registers/`: `deferred.md`, `open_questions.md`, `evidence_record.md`, `capabilities.md` (living lists; rows close)
- `docs/_auxiliary/`: status-tagged temporary proposals (committed; files close)
- `docs/session/`: author-scoped scratchpads (transient, gitignored)
- `docs/spec/`: transient pass specs (gitignored)
- `docs/_inbox/`: between-session carryovers (transient, gitignored)
- `docs/_archive/`: closed passes (gitignored; frozen)

`DECISIONS.md` at the repo root is the append-only decision ledger.
`DESIGNER_PROJECT_INSTRUCTIONS.md` at the repo root is the tracked copy of the
designer's project instructions; its body is exactly the text installed in the
Claude project, and Art installs each new version in the app. Art's account-level
preferences are not kept in this repository.

Do not modify files in `docs/` unless explicitly asked — this protects designer-authored
documents. The transient folders `docs/session/`, `docs/spec/`, and `docs/_inbox/` are
exempt: they are gitignored, their writers are named by the matrix, and continuous
modification is their purpose.

## Document ownership

> Authored/ratified by the designer; Claude Code applies
> edits to this section but does not originate them. Canonical location — other
> docs reference this table, never duplicate it.

| Artifact | Class | Author (content authority) | Executor (applies + commits) | Trigger |
|---|---|---|---|---|
| `README.md` | Authored | narrative: the designer; technical accuracy: Claude Code | Claude Code | staleness hook; stage ships |
| `CHANGELOG.md` | Ledger | Claude Code (git-cliff) | Claude Code | stage release |
| `DECISIONS.md` | Ledger | all actors propose via `DECISION:` entries; the spec names what is written | Claude Code | batch pass |
| `CLAUDE.md` | Authored | Claude Code (session-start, ownership, file-class, scratchpad, naming, and tools sections: the designer) | Claude Code | arch/workflow change |
| `DESIGNER_PROJECT_INSTRUCTIONS.md` | Authored | the designer; the body is exactly the text installed in the app | Claude Code commits; Art installs in the app | instructions change |
| `project_development_plan.md` | Authored | Claude Code | Claude Code | milestone / tool / arch / close |
| `cliff.toml`, `.github/workflows/*`, `.claude/settings.json` | Authored | Claude Code | Claude Code | tooling change |
| `docs/SUMMARY.md` | Ledger | the designer | Claude Code | batch pass |
| `docs/LEARNING_PLAN.md`, `docs/DEV_PLAN.md` | Authored | the designer | Claude Code | batch pass |
| `docs/SOP.md` | Authored | the designer | Claude Code | process change |
| `docs/stages/STAGE_0N.md` | Authored | the designer | Claude Code | stage start; piece boundary |
| `docs/registers/deferred.md`, `docs/registers/open_questions.md` | Register | the designer (destinations named in the spec) | Claude Code | batch pass |
| `docs/registers/evidence_record.md` | Register | every actor proposes via `EVIDENCE:` entries; the designer drafts each record and gives a lean; Art rules on what enters and on every field required at `Assessed` | Claude Code | learning close; stage sync |
| `docs/registers/capabilities.md` | Register | Art promotes evidence into a capability; the designer drafts | Claude Code | stage sync |
| `docs/_auxiliary/*.md` | Temporary | the designer drafts; Art decides status flips | Claude Code (via the spec); Art directly for his own files | continuous; swept at close |
| `docs/_inbox/carryover_<pass>.md` | Transient | Art (between sessions), the designer (post-close thoughts), or Claude Code (post-reconciliation moves); every entry carries author and date | writer creates; Claude Code archives | between sessions; close |
| `docs/_archive/**` | Archive | Claude Code (moves at close) | Claude Code | close |
| `docs/session/code_scratchpad_<pass>.md` | Transient | Claude Code (sole) | Claude Code | continuous |
| `docs/session/code_report_<pass>.md` | Transient | Claude Code (sole) | Claude Code writes at close; the designer audits before archive | close |
| `docs/session/designer_scratchpad_<pass>.md` | Transient | the designer (sole) | the designer writes; Claude Code archives at close | continuous |
| `docs/spec/*` | Transient | the designer (sole) | Claude Code consumes + archives | close |
| every folder `README.md` | Readme | the designer | Claude Code | folder convention change |
| `~/.claude/memory/{user_background,feedback_recaps,working_principles}.md` | Authored | **Claude Code (sole)**; all actors propose via `MEMORY:` entries | Claude Code | batch pass |
| `~/.claude/memory/MEMORY.md`, `projects/<p>/memory/*` | Authored | Claude Code (auto) | memory system (not hand-edited) | automatic |
| `~/.claude/CLAUDE.md` (global) | Authored | Art | Art | as needed |

> **Executor rule.** Every artifact has exactly one author, assigned by principle. For
> `docs/_inbox/` carryovers the unit is the entry, and the entry form names its author.
> The git boundary is a *proxy* for this: in-repo ⇒ Claude Code applies + apostrophe-greps
> + commits, keeping apply/verify/commit atomic where git lives. Where there is no
> commit (out-of-repo memory; gitignored transients in `docs/session/`, `docs/spec/`,
> `docs/_inbox/`, `docs/_archive/`), the proxy does not bind and the author is named
> explicitly — memory files are Claude Code's, with all actors proposing via their
> own scratchpads. Auto-memory remains the memory system's.
> **Read all, write one:** each actor reads every scratchpad and writes only its own.
> The Executor column must obey this rule; that is the audit.

Principle: settled *project* conventions live in-repo where every actor and Art can
see them; memory holds *cross-project* principles (settled but repo-agnostic — a
single repo cannot be the source for a convention that outlives it) plus
provisional/in-flight facts. Promote a settled project convention from memory into
this file; keep trans-project principles in memory.

## File classes

> Class is a file's maintenance behaviour; ownership is who authors it. A file has
> exactly one class. Shape is how a file stores its records; class sets the edit rule
> and shape sets the storage form, and one does not decide the other. Procedures that
> act on a class: `docs/SOP.md`.

| Class | Files | Lifecycle and edit rule |
|---|---|---|
| Authored | `CLAUDE.md`, `README.md`, `DESIGNER_PROJECT_INSTRUCTIONS.md`, `project_development_plan.md`, `docs/SOP.md`, `docs/DEV_PLAN.md`, `docs/LEARNING_PLAN.md`, `docs/stages/*`, `.env.example`, `.gitignore`, `cliff.toml`, workflows, memory files | Replace in place; a changed decision gets a `DECISIONS.md` line |
| Ledger | `DECISIONS.md`, `CHANGELOG.md`, `docs/SUMMARY.md` | Append-only within its structure; never reflow or rewrite; correct by appending a dated line |
| Register | `docs/registers/*.md` (not its README) | Rows have a lifecycle; correct in place with a date; numbers are never reused; the file never closes. Table-only shape: a closed row moves to the file's Closed section. Indexed two-part shape: a closed row and its section stay, and the `Archive` cell points to what consumed it |
| Temporary | `docs/_auxiliary/*.md` (not its README) | Status-tagged; replace in place while `in-progress`; frozen and archived once `closed` |
| Transient | `docs/session/*`, `docs/spec/*`, `docs/_inbox/*` (not READMEs) | Pass-scoped; gitignored; archived at close |
| Archive | `docs/_archive/**` (not its README) | Frozen once written; gitignored |
| Readme | every folder `README.md` | Static; edited only when the folder's convention changes |
| Code | `*.py`, `tests/`, `pyproject.toml`, `uv.lock` | Governed by the commit workflow and CI, not by the doc process |

## Scratchpad protocol

Each actor appends dated typed bullets to its own file in `docs/session/` as work
happens: `SHIPPED` / `DECISION` / `LEARNED` / `EXTERNAL` / `FLAG` / `DEFERRED` /
`IDEA` / `MEMORY` / `EVIDENCE`. Files are named `<actor>_scratchpad_<pass>.md`. No
actor edits another's file. Capture if it would change a decision or be lost
otherwise. Full process: `docs/SOP.md` sections 3 and 4.

## Naming and wording

- A name says what the thing is and what it does: files, folders and actors alike.
- Field, column and data-file names are snake_case (`drew_on`, never `drewOn` or
  `Drew on`). Index headers in a register stay Title Case as display labels.
- Refer to a file by its name, never as "the draft" or "the file".
- Word a rule for all actors, never for an exact number of them; another actor may
  be added.

## Tools on Art's machine (the designer)

The designer reads Art's machine through the `Filesystem` connector or the
`secure-shell` read-only set: `date ls cat head tail grep wc stat diff cmp realpath
basename dirname which du shasum md5sum cut tr safe-find`. It runs nothing else the
shell allows: no git, no `safe-*` writer, no `rmdir`; Claude Code owns git. It writes
through the `Filesystem` connector (never the container's own file or shell tools,
which succeed on the wrong machine), and only its own scratchpad, its files in
`docs/spec/`, and post-close carryover lines. Verify a write with a follow-up listing
rather than the tool's return value. The connector's `edit_file` can silently curl
straight apostrophes, so any file that will be committed goes through Claude Code's
`str_replace` plus the apostrophe grep. Ask before the first read or write in a
directory this project has not visited.

## Commit workflow

Before committing: show the git diff and proposed commit message for review.
Once confirmed, run `git add`, `git commit`, and `git push` together without
asking again.

Exception: `docs/session/code_scratchpad_<pass>.md` is exempt from the
show-diff-and-await-approval rule (Art, 2026-08-01). It is sole-authored, gitignored,
and never committed; appends happen the moment material surfaces.

## Environment

Requires a `.env` file with:

```
PAPRIKA_EMAIL=...
PAPRIKA_PASSWORD=...
```

HTTP mode (`MCP_TRANSPORT=http`) also requires at least one
`MCP_API_KEY_<DEVICE>=<token>` (ASCII; generate with
`python -c "import secrets; print(secrets.token_urlsafe(32))"`), and `MCP_HOST`,
if set, must be an IP literal other than `0.0.0.0`/`::`. Full contract:
`.env.example`.
