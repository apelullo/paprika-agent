# Learning & Development Summary

> Chronological record of project milestones, design decisions, and concepts
> learned. Updated at the end of each working session or major milestone.
> Primary audience: Art (for reflection and blogging) and recruiters.

---

## Executive Summary

**Project:** Paprika Agent — an MCP server connecting Claude Desktop to the
Paprika recipe manager app via its unofficial API.

**Developer:** Art Pelullo, Data Science Lead with nearly seven years at Penn
Medicine now expanding into modern AI Engineering. Bringing strong Python
fundamentals, algorithmic thinking, and data science intuition into production
software engineering, deliberately and in the open.

**Stack:** Python 3.13 · FastMCP · Starlette · httpx · uv · pytest and
pytest-httpx · ruff · pre-commit · GitHub Actions · Claude Desktop (MCP client)

**What's been built:** Stage 1 (v0.1.0): a fully tested, CI-gated, publicly
released MCP server with four tools (`list_recipes`, `get_recipe`,
`search_recipes`, `sync_recipes`), a demo video, and a conventional commit
history. Stage 2 so far (Pieces 0 to 3): env-driven configuration with
fail-closed defaults, transport wiring, a composition-root server factory,
per-device bearer-token auth at FastMCP's verifier seam, an unauthenticated
health route pinned by a guard test, a three-tier test suite with CI enforcing
the split (89 tests at the Piece 3 close), and a documented two-actor
development process (SOP v4) with a decision ledger and registers.

**Key strengths demonstrated:** Architecture judgment (principled reversals of
locked decisions; the composition root and narrowest-seam auth adopted on
reasoning, not habit), scope discipline (deliberate widenings written down, a
deferred register reviewed at every close), verification discipline
(unverified claims caught and corrected; read over infer is a working
principle), and process design (the v4 documentation process and the
design-then-implement teaching cadence are his).

**Active growth areas:** Testing-design intuition ("the intuition yet to know
how this will affect testing design downstream"), hands-on implementation reps
now that Claude Code does the typing, and the security and operations practice
that Stages 6 and 7 bring.

---

## Chronological Log

### 2026-05-15 — Project Initialization & MCP Foundations

**Commits:** `7626b3a` → `f75e887`

#### What was built
- Project scaffolded with `uv`, Python 3.13, FastMCP
- `list_recipes` implemented: authenticates with Paprika API, fetches all
  recipe IDs, fetches full data per recipe (N+1 calls), returns name list
- Identified N+1 API call problem; refactored to module-level in-memory cache
  (`_recipe_cache`) populated once on first tool call (`_populate_cache()`)
- Added `_name_index` (lowercase name → uid) for O(1) name lookups —
  **Art's idea**, proposed before Claude Code could suggest the naive loop
- `get_recipe` implemented: case-insensitive exact name match via `_name_index`
- `_normalize()` helper added: lowercases + normalizes curly apostrophes
  (`\u2018`, `\u2019`) to straight quotes for consistent matching
- `search_recipes` implemented: substring + token-order-independent matching
  across recipe titles
- Apostrophe encoding bug caught and fixed via manual testing
- Descriptive error returns added (`dict | str`) instead of silent `None`
- Full pytest suite: unit tests for pure functions, monkeypatched cache/tools,
  async integration tests with `pytest-httpx`
- ruff lint + format + pre-commit hooks configured
- GitHub Actions CI: ruff check, ruff format, pytest gates on push + PR
- PostToolUse hook: polls GitHub Actions every 5s (max 120s) to report CI
  results in terminal after every push — Art's solution to race condition
  between push and CI spin-up
- `CLAUDE.md` written: architecture, caching strategy, commit workflow,
  test/run instructions for Claude Code
- `project_development_plan.md` written: current state, milestones, roadmap
- `docs/` folder created with SUMMARY, LEARNING_PLAN, DEV_PLAN

#### Concepts learned
- **Module-level state** — Python equivalent of file-scoped globals in C;
  variables declared at the top of a `.py` file persist for the server's
  lifetime
- **N+1 query problem** — fetching a collection then looping to fetch each
  item individually; solution is eager population into a cache
- **Inverted index** — secondary dict keyed by a lookup field (name → uid)
  enabling O(1) lookup without scanning the full collection; same concept
  underlying database indexes
- **Lazy initialization** — populate on first use, not at import time;
  `if _recipe_cache: return` guards the expensive operation
- **DRY (Don't Repeat Yourself)** — extracting shared logic into a helper
  (`_populate_cache`) so multiple tools share one implementation
- **Incremental sync pattern** — set difference (`new - cached`) to find
  only what's missing; symmetric difference for two-way sync
- **MCP tool anatomy** — `@mcp.tool()` decorator, async functions, input
  schemas inferred from type annotations, docstrings as LLM-readable contracts
- **Conventional commits** — `feat:`, `fix:`, `docs:`, `ci:`, `test:`,
  `chore:` prefixes; tight scope per commit; *what* + *why* in message body
- **pytest patterns** — `monkeypatch` for module-level state, `pytest-httpx`
  for async HTTP mocking, `@pytest.mark.anyio` for async tests
- **Pre-commit hooks** — client-side lint gates that run before every commit
- **GitHub Actions CI** — push/PR triggered workflows; `uv sync` for
  reproducible installs; ruff + pytest as gates
- **Race condition (CI polling)** — `gh run watch` could miss a run that
  finished before the watch started; solved with a poll loop + timeout
- **README as living document** — public repo README must reflect current
  reality; staleness signals inexperience to senior engineers
- **CLAUDE.md** — project-level instruction file read by Claude Code at
  session start; encodes architecture, conventions, and workflow

#### Design decisions made
- Cache keyed by `uid` (not name) — uid is stable, names can change
- `_name_index` separate from `_recipe_cache` — separation of concerns;
  lookup index vs. data store
- Single `server.py` for now — appropriate for current scale; split into
  modules when second file is warranted (trigger: mypy addition)
- `asyncio.Semaphore(5)` — throttles concurrent Paprika API calls to avoid
  overwhelming a slow third-party server
- `httpx.AsyncClient(timeout=30)` — generous timeout for slow API
- `dict | str` return type on tools — honest about error states; LLM reads
  the string and handles it gracefully

### 2026-05-15 — Planning Docs & Hook Fix

**Commits:** `20c5c56` → `22b1657`

#### What was built
- `docs/` folder created with three human-facing planning documents
- `CLAUDE.md` Planning section updated with ownership boundary
- PostToolUse hook bug identified and fixed

#### Concepts learned
- **Shell glob matching in hook `if` conditions** — `*` matches any sequence;
  leading `*` required to match a non-prefix substring
- **Hook silent failure mode** — mismatched `if` condition produces no error;
  invisible until noticed by absence of expected output

#### Design decisions made
- `docs/` is human-facing and write-protected from Claude Code unless
  explicitly asked

### 2026-05-16 — README, License, AI Workflow, Tool Design Philosophy & Roadmap Restructure

**Commits:** `8b58109` → `8c6c390`

#### What was built
- MIT license added (`LICENSE`)
- README: Features, Quick Start, Architecture sections added/updated
- CI gap closed: ruff lint + format checks added to `ci.yml`
- README staleness check: pre-commit hook (`scripts/check_readme_staleness.sh`)
  warns when `server.py` is modified without `README.md`; non-blocking (exit 0)
- `docs/DEV_PLAN.md` restructured: stage order revised to prioritize ML
  before infrastructure (Stage 2.5 added, Stage 4 = semantic search,
  Stage 5 = recommender, Stage 6 = cloud/app/MLOps)
- `~/.claude/memory/user_background.md` updated: career context, target
  roles, growth areas, building-in-the-open intent
- `~/.claude/CLAUDE.md` updated: added instruction to not re-show diff
  after user confirms — prevents hesitation loop in Claude Code
- Doc update process formalized in `SUMMARY.md`
- Six-file documentation system fully synchronized

#### Concepts learned
- **MIT license** — most permissive open source license; absence signals
  inexperience; required before public promotion
- **Quick Start design** — prerequisites → install → configure → run →
  connect; zero to working in under 5 minutes with no guessing
- **Architecture vs. systems thinking** — "did you think about tomorrow
  while building today?"; intentionality about change, not just efficiency;
  architectural restraint (what you leave out) is as important as decisions made
- **Division of labor between AI tools** — project chat holds learning arc
  and continuity; Claude Code holds execution context; execute where the
  context lives; copy-paste handoffs introduce errors
- **Tool design philosophy for LLMs** — four reasons tools beat LLM
  reasoning for retrieval: context scarcity, determinism, composability,
  latency/cost at scale
- **The shifting tool/LLM boundary** — not fixed; reassess periodically;
  current rule: tools for deterministic lookup, external state, computation,
  or data too large for context
- **Relevance density** — context quality = signal-to-token ratio, not raw
  size; optimizing for relevance density is a recurring design concern
- **Context sizing intuition** — not a fixed threshold; calibrate iteratively
- **Edge cases: reasoning as a tool** — chain-of-thought as structured
  scratchpad; reasoning/synthesis not categorically exempt from tools
- **ML before infrastructure** — for DS/AI engineer portfolio, ML is the
  differentiator; infrastructure wraps it, not the reverse
- **`/context` vs `/clear` in Claude Code** — `/context` shows token usage
  breakdown by category (useful diagnostic); `/clear` resets conversation
  context; restarting Claude Code alone does not clear context fully
- **Pre-commit hook design** — `exit 0` makes a hook advisory (warns but
  never blocks); `--cached` checks staged files only, not working tree;
  `always_run: true` fires regardless of which files changed
- **Claude Code hesitation loop** — re-showing diffs after confirmation is
  a context/instruction conflict; solved by explicit global `CLAUDE.md` rule

#### Design decisions made
- Roadmap reordered: Stage 2 compressed, Stage 2.5 (local DB) added,
  Stage 4 = semantic search, Stage 5 = recommender, Stage 6 = cloud/ops
- Portfolio narrative rewritten to target DS, AI engineer, analytics
  engineer roles explicitly
- Doc update process formalized as a named, repeatable workflow
- README staleness check implemented as advisory pre-commit (Option A)
  rather than blocking CI (Option B) — solo project, discipline sufficient

### 2026-05-21 — Input Validation, Test Philosophy & Doc Update Process Redesign

**Commits:** `60f4650` → `16267fc`

#### What was built
- `MAX_QUERY_LENGTH = 200` module-level constant added after `PAPRIKA_API`
- `_validate_input_string(value, param, tool) -> None` helper added after
  `_normalize()` — raises `ValueError` with `[tool] 'param' must be a
  non-empty string.` or `[tool] 'param' exceeds 200 characters.`
- Called in `get_recipe` (param="name") and `search_recipes` (param="query")
  as first line after `_populate_cache()`
- Redundant `if not tokens: return "Please provide a search query."`
  guard removed from `search_recipes` — now covered by validation
- Function renamed during session: `_validate_query_string` →
  `_validate_input_string` ("query" implied search-specific; function is
  general-purpose)
- Unicode curly apostrophe characters in `_normalize` were accidentally
  corrupted during editing — caught via git diff, diagnosed by comparing
  hex code points, restored from HEAD
- Test suite grew from 15 → 20 tests:
  - `test_search_recipes_empty_query` updated to expect `ValueError`
    instead of string return (contract change)
  - `test_get_recipe_empty_name` — empty string raises `ValueError`
  - `test_get_recipe_name_too_long` — name > 200 chars raises `ValueError`
  - `test_search_recipes_query_too_long` — query > 200 chars raises `ValueError`
  - `test_populate_cache_already_warm` — verifies no HTTP calls on warm cache
  - `test_validate_input_string_whitespace_only` — unit test for helper
    directly; `_validate_input_string` imported explicitly
- Doc update process redesigned: Step 0 added (`session_update.md` handoff
  from Claude Code to this chat); `HANDOFF.md` ownership moved to this
  chat and integrated into Step 1; Step 3 revised to close feedback loop

#### Concepts learned
- **FastMCP/Pydantic input validation** — FastMCP uses Pydantic v2 to
  validate tool inputs from type annotations before the function body runs;
  type coercion handles wrong types (e.g. `123` → `"123"`); semantic
  errors (empty string, oversized input) require manual guards
- **Unit vs. integration tests** — unit tests verify logic of a single
  function; integration tests verify wiring (that the function is called
  from the right place); distinct concerns, not redundant coverage
- **DRY in tests** — test the helper's logic once directly; test each
  caller once for wiring; avoid re-testing logic through every caller
- **Constants vs. config files** — module-level constant is correct when
  the value is environment-invariant; promote to config/env var only when
  it needs to differ across environments or be user-configurable
- **`ValueError` in FastMCP** — caught by FastMCP and surfaced as a
  structured error message to the LLM, not a raw traceback; LLM sees
  something actionable and can self-correct
- **Validation order tradeoff** — validation after `_populate_cache()`
  means a cold cache is warmed before bad input is rejected; functionally
  fine (cache is warm for all subsequent calls); could be before for
  maximum efficiency, but not worth changing at this scale

#### Design decisions made
- `_validate_input_string` chosen over `_validate_query_string` — more
  honest about scope; function validates any string param, not just queries
- `MAX_QUERY_LENGTH = 200` as module-level constant — fixed ceiling for
  abuse protection, not a semantic boundary; dynamic calculation
  (e.g. `longest_name * 2`) rejected: creates moving validation boundary,
  surprising behavior if recipes are deleted
- `sync_recipes` scoped to single-account — incremental ID set diff +
  full refresh as escape hatch; named distinctly from future `merge_recipes`
- `merge_recipes` placed in Stage 2.5 — two-account merge requires
  persistent DB to make conflict resolution tractable; conflict strategies:
  keep both, last-write-wins via timestamp, manual override
- Account similarity metric flagged as future idea (no stage assigned) —
  aggregate distance across two recipe collections; natural Stage 5 input
- Doc update process redesigned: Step 0 (`session_update.md`) is the
  key — enables full context cascade from Claude Code → this chat → Claude
  Code; `HANDOFF.md` owned by this chat, not Claude Code

### 2026-06-02 — search_recipes Scope Decision, Demo, v0.1.0 Release

**Commits:** `fa6f327` → `3906d63`

#### What was built
- `search_recipes` empty-results message updated: now returns
  `f"No recipes found matching '{query}' in recipe titles. Ingredient,
  source, and natural language search are coming in a future update.
  Try a different title keyword or a more specific term."` — honest
  about current limitations, sets user expectations without clutter
- `assets/` directory structure created:
  - `assets/demos/stage_01/` — stage-specific demo material
  - `assets/images/` — project-wide images
  - `assets/archive/` — gitignored; for working files and drafts
  - `.gitignore` updated: `assets/archive/`, `assets/**/*.mov`
- Demo files added:
  - `assets/demos/stage_01/paprika_demo_stage01_15fps.mp4` — compressed
    from 11MB to 3MB via `ffmpeg -vcodec libx264 -crf 28 -preset slow`
  - `assets/demos/stage_01/paprika_demo_stage01_script.docx`
- README Demo section added: `<video>` tag with GitHub user-attachments
  CDN URL (the only src format GitHub's README sanitizer allows for
  inline video playback)
- v0.1.0 tagged and released:
  - `gh release create v0.1.0` created the tag prematurely at `09faa48`
  - Tag moved to final HEAD after demo commits: remote tag deleted,
    CHANGELOG regenerated and committed (`3906d63`), retagged at HEAD,
    GitHub release republished from Draft state
  - Final release: https://github.com/apelullo/paprika-agent/releases/tag/v0.1.0

#### Design decisions made
- **`search_recipes` expansion deferred to Stage 4** — without semantic
  understanding, multi-field search adds noise not signal; the LLM cannot
  reliably distinguish title match from ingredient match from source match;
  source search is not deterministic either ("cookie and kate" vs
  "cookieandkate.com" vs "Garlic & Zest"); tool selection ambiguity
  between `search_recipes` and a hypothetical `find_recipes_by_source`
  is worse than the search problem itself; Stage 4 semantic search solves
  all of this correctly and without clutter
- **Empty-results message is a bridge, not a fix** — honest signal to
  the user that the limitation is known and being addressed; does not
  fire on every search, only on zero results
- **Test for empty-results message** — `test_search_recipes_no_match`
  asserts `"No recipes found"` only, not the specific hint text;
  deliberate: the hint copy will change in Stage 4 and a test that
  asserts specific message wording would produce false negatives on
  improvement; test behavior contracts, not message copy
- **Asset directory structure:** zero-padded stage folders
  (`stage_01`, `stage_02`) for correct alphabetical sort at 10+ stages;
  `assets/archive/` gitignored for working files; `*.mov` globally
  ignored under `assets/`
- **ffmpeg installed** (`brew install ffmpeg`) — available for future
  video/audio processing; compression target was crf 28, no explicit
  size target set
- **GitHub video embedding constraint documented** — three approaches
  tried before one worked: relative path (stripped), release download
  URL (stripped), drag-drop via GitHub issue editor to get
  `user-attachments/assets/UUID` URL (works); 10MB issue attachment
  limit required compression first; this is a one-time GUI step per demo

#### Concepts learned
- **Search system design — field ambiguity** — without semantic
  understanding, you can't distinguish what kind of thing the user is
  searching for; "garlic" could be a title word, an ingredient, or a
  source name; naive multi-field search returns all three and is
  unpredictable; the right solution is semantic search, not more fields
- **Tool selection ambiguity as a design cost** — if the LLM has to
  guess between two tools based on fuzzy signals, the complexity moves
  from the implementation into the tool boundary, which is worse because
  it's invisible and harder to debug
- **Test behavior contracts, not message copy** — assert the invariant
  ("no match returns a non-empty string indicating nothing was found"),
  not the specific wording; wording that's designed to change produces
  false negatives if tested literally
- **GitHub README video embedding** — `<video>` tags only render with
  `user-attachments/assets/` URLs; relative paths and release download
  URLs are stripped by GitHub's sanitizer; the only reliable method is
  drag-drop upload via the GitHub issue editor
- **`brew install --cask` vs `brew install`** — `--cask` is for GUI
  Mac applications; `brew install` is for CLI tools
- **Git tag management** — `git push origin --delete v0.1.0` deletes a
  remote tag; `gh release edit v0.1.0 --draft=false` publishes a Draft
  release; `gh release list` shows release state
- **ffmpeg compression** — `libx264 -crf 28 -preset slow`; CRF
  (Constant Rate Factor) controls quality/size tradeoff; lower = better
  quality, larger file; 28 is a reasonable default for screen recordings

### 2026-05-22 — sync_recipes, Cache Flag, Bug Fixes & Test Suite

**Commits:** `9db09f5` → `7e9e0af`

#### What was built
- `sync_recipes` tool — two modes:
  - `incremental` (default): fetches uid/hash pairs from API, diffs against
    `_recipe_cache` by hash, fetches only new/changed recipes, removes
    deleted ones from both `_recipe_cache` and `_name_index`; handles
    name changes by removing stale `_name_index` entry before updating
  - `full`: resets `_cache_populated`, clears cache and index, calls
    `_populate_cache()`
  - Cold cache guard: delegates to `_populate_cache()` if not yet populated
  - `global _cache_populated` hoisted to top of function (Python requires
    `global` before any reference, not just before assignment)
  - `strict=True` on `zip(to_fetch, fetched)` — surfaces length mismatch
    loudly if `asyncio.gather` assumption ever breaks
- `_cache_populated: bool = False` module-level flag — replaces
  `if _recipe_cache:` guard in `_populate_cache()`; correctly handles
  zero-recipe accounts where the old guard caused a re-fetch on every call
- README updated: `sync_recipes` bullet in Features; `_cache_populated`
  sentence in Architecture
- Test suite grew from 20 → 30 tests; 10 new `sync_recipes` tests:
  cold cache, incremental add/edit/unchanged/delete/rename, full refresh,
  full refresh zero-recipe, flag reset regression, invalid mode
- `test_populate_cache` apostrophe regression fixed: assertion now uses
  `{_normalize("Mom's Soup"): "uid-1"}` so expected key goes through same
  transform as actual — encoding of source literal becomes irrelevant
- `test_sync_recipes_invalid_mode` match pattern fixed: uses
  `match=r"\[sync_recipes\].*must be"` to avoid apostrophe encoding issues
  entirely

#### Bugs caught and fixed
- **Full refresh no-op bug** — after adding `_cache_populated`, full
  refresh cleared `_recipe_cache`/`_name_index` but didn't reset the flag,
  so `_populate_cache()` was a no-op and cache was left permanently empty;
  fix: reset `_cache_populated = False` before calling `_populate_cache()`
- **Zero-recipe account re-fetch bug** — `if _recipe_cache:` guard in
  `_populate_cache()` treated empty cache as cold, causing re-fetch on
  every tool call for accounts with no recipes; fix: `_cache_populated`
  flag tracks population state independent of cache contents
- **Curly apostrophe regression in tests** — Edit call introduced U+2019
  into test assertion; invisible to human eye, caught by comparing hex
  bytes; fix: use `_normalize()` in assertions so encoding of source
  literal is irrelevant

#### Concepts learned
- **Hash-based sync** — content fingerprint (`hash`) detects edits without
  timestamp; more reliable than timestamps for "did this change" questions;
  a hash change means content changed, regardless of when
- **Boolean sentinel flag** — `_cache_populated` separates "never populated"
  from "populated but empty"; the old `if _recipe_cache:` guard conflated
  two distinct states; sentinel is the clean fix
- **`asyncio.gather` behavior** — all results arrive together when the last
  coroutine finishes; use `asyncio.as_completed()` if per-result processing
  is needed before all are done
- **`strict=True` on `zip()`** — raises `ValueError` if iterables have
  different lengths; surfaces logic errors loudly rather than silently
  truncating
- **Regression tests** — written specifically to verify a bug that was
  found and fixed doesn't return; `test_sync_recipes_full_refresh_repopulates
  _after_flag_reset` is a regression test for the full refresh no-op bug
- **`pytest.mark`** — pytest's tagging system; `@pytest.mark.anyio` changes
  *how* a test runs (async event loop); `@pytest.mark.integration` is a
  custom mark that changes *when/where* it runs (excluded from CI); marks
  can be stacked
- **Mocked vs. live integration tests** — mocked tests intercept all HTTP
  calls and run safely in CI; live tests call real external systems, require
  credentials, and run manually or in a separate pipeline; `tests/integration/`
  directory convention with `-m "not integration"` in CI to exclude them
- **Call counter pattern in tests** — monkeypatching with a list that
  appends on each call; `assert fetch_calls == []` is more explicit and
  debuggable than relying on `httpx_mock` to error on unexpected requests
- **Plan mode vs. direct execution in Claude Code** — use plan mode when
  the prompt leaves meaningful decisions to Claude Code, touches 3+ files,
  or introduces a new pattern; skip it when the prompt fully specifies
  behavior and follows existing patterns
- **Architectural seam awareness** — `server.py` currently does two things:
  MCP server + Paprika API client; the seam is visible but not yet painful;
  Stage 2.5 will force the split into `server.py`, `paprika_client.py`,
  `db.py`
- **Reading code you didn't write** — parallel review of `server.py` and
  `test_server.py` during implementation builds code-reading intuition;
  transfers directly to code review, debugging, and onboarding
- **Engineering intuition** — sensing a seam or design tension before being
  able to articulate it formally is a sign of developing architectural taste;
  the feeling surfaces before the vocabulary does

#### Design decisions made
- `_cache_populated` contract: any future code path that clears
  `_recipe_cache`/`_name_index` must also reset `_cache_populated = False`;
  currently only `sync_recipes` full refresh does this; Stage 2.5 will
  replace the caching mechanism with persistent storage
- Zero-recipe account messaging deferred — `list_recipes`, `get_recipe`,
  `search_recipes` return generic "not found" for empty accounts,
  indistinguishable from a real miss; accepted as low-priority edge case
- Hash assumption: Paprika hash field covers all recipe content; to be
  verified by live integration test against Test Recipe account; not
  blocking Stage 1 completion
- Live integration tests: will live in `tests/integration/`, use
  `@pytest.mark.integration`, be excluded from CI with
  `-m "not integration"`; written when hash verification test is built
- `sync_recipes` race conditions noted but not fixed: recipe created between
  list fetch and detail fetch is missed until next sync (unavoidable);
  concurrent `sync_recipes` calls are safe (mutation phase has no await
  points); deleted recipe between list and detail fetch handled by
  `if recipe is None: continue`

### 2026-05-19 — git-cliff, Version Tags & Changelog Workflow

**Commits:** `53d8755` → current

#### What was built
- `git-cliff` added as dev dependency (`git-cliff==2.13.1`)
- `cliff.toml` configured: groups commits by type, body/footer included,
  conventional commit format, sorts oldest-first
- `CHANGELOG.md` generated from full commit history — all commits land in
  `[Unreleased]` until version tags are introduced
- `docs/DEV_PLAN.md` updated: Version Tag Map added (v0.1.0 → v1.0.0),
  target tag added to each stage header, CI automation trigger documented
  for Stage 4-5, Stage 1 status bumped to ~95%
- `docs/SUMMARY.md` + `docs/LEARNING_PLAN.md` synced to reflect all
  completed Stage 1 items

#### Concepts learned
- **git-cliff** — generates `CHANGELOG.md` from conventional commit history;
  config-driven (cliff.toml); output quality directly reflects commit
  message discipline
- **Version tags vs. CI wiring** — two separate concerns; tagging is manual
  and immediate (one command per stage completion); CI automation of
  changelog regeneration is deferred to Stage 4-5 when release cadence
  warrants the overhead
- **Version tag workflow (manual, until Stage 4-5):**
  ```bash
  git tag v0.1.0
  git push origin v0.1.0
  uv run git-cliff --output CHANGELOG.md
  git add CHANGELOG.md && git commit -m "chore: update changelog for v0.1.0"
  git push
  ```
- **`[Unreleased]` vs versioned sections** — without tags, all commits land
  in one bucket; tags create named release sections grouping commits between
  them; the changelog becomes a versioned history, not a running log
- **CI tag trigger** — `on: push: tags: ['v[0-9]*']` fires only on tag
  pushes, not every commit; avoids changelog noise on small changes
- **Config file formats recap** — `.toml` (declarative, Python-friendly,
  used for pyproject.toml + cliff.toml), `.yaml` (declarative, DevOps-
  friendly, used for GitHub Actions), `.json` (strict, used for Claude
  Desktop config), `.env` (simple KEY=VALUE, used for secrets)
- **DevOps = CI/CD configured in YAML** — the GitHub Actions workflow
  is a DevOps task; declarative description of what runs, when, and where

#### Design decisions made
- `CHANGELOG.md` committed and tracked (not gitignored) — it's a portfolio
  artifact and living document
- git-cliff run manually between tags until Stage 4-5 CI automation
- Version tag map established: v0.1.0 (Stage 1) → v1.0.0 (Stage 6)
- Stages 2 + 2.5 share a tag (`v0.2.0`) — logical unit of work

---

### 2026-06-25 — server.py Refactor: Structural Split (A) + Logical Extraction (B)

**Commits:** `24c9d45` → `090c099`

> The seam flagged on 2026-05-22 ("server.py does two things... visible but not
> yet painful") became an enforced architectural boundary. Two pieces:
> **A built the boundary (structural); B sealed it (logical).**

#### Piece 0 (A) — Structural refactor

**What was built**
- Split `server.py` → `server.py` + `paprika_client.py`. Constants, the three cache
  globals, and five helpers (`get_token`, `fetch_recipe`, `_normalize`,
  `_validate_input_string`, `_populate_cache`) moved **verbatim**; zero logic change.
  `server.py` references everything via the `paprika_client.` prefix.
- Test rewrite: blanket `server.` → `paprika_client.` (86 sites) + 3 bare call sites
  re-qualified. New import block: from-import only never-patched names (`PAPRIKA_API`,
  `_normalize`, `_validate_input_string`); `_populate_cache` and `fetch_recipe` left
  module-referenced because they are monkeypatched.
- `global _cache_populated` removed from `sync_recipes`; the full-refresh flag write
  became `paprika_client._cache_populated = False`.
- Gate: **30 passed**, ruff clean. CI `28186455401` → success.

**Contribution to separation of concerns / state ownership**
- *SoC:* established the **file boundary** — MCP-protocol concerns (`server.py`) vs
  Paprika-API/cache concerns (`paprika_client.py`). Built the two rooms.
- *State ownership:* relocated cache state into `paprika_client`, but ownership was
  **not yet exclusive** — `sync_recipes` still reached across to write the flag.
  Moved the state; did not yet seal it.

**Risk noted:** no test exercises the relocated flag write (every full-refresh test
mocks `_populate_cache`), so a bug — bare `_cache_populated = False` silently becoming
a dead function-local — would pass green. Verified correct **by eye**, not by tests.

#### Option B — Logical refactor

**What was built**
- Extracted sync orchestration into `paprika_client.sync(mode) -> SyncResult`
  (cold/full/incremental logic moved out of `sync_recipes`, un-prefixed, with
  `global _cache_populated` restored and structured returns).
- `SyncResult` dataclass: `mode` / `total` / `added` / `updated` / `removed`.
- `sync_recipes` reduced to **validate → delegate → format**: validates the mode
  (validation stays in the wrapper), calls `sync()`, branches on `result.mode` to
  build the same prose. Output **byte-identical** (runtime-verified, em-dash included).
  Removed `import asyncio` and `import httpx` from `server.py`.
- Tests: 9 orchestration tests retargeted onto `paprika_client.sync()` asserting
  `SyncResult` fields (renamed `test_sync_recipes_*` → `test_sync_*`); 1 validation
  test kept on the wrapper; 3 new formatting tests mock `sync` to isolate the prose
  layer. **30 → 33 tests.**
- Gate: **33 passed**, ruff clean. CI `28201385695` → success.

**Contribution to separation of concerns / state ownership**
- *SoC:* **completed** the boundary. `server.py` owns only MCP concerns (tools +
  presentation); `paprika_client` owns all API orchestration. Proof: `server.py` no
  longer imports `asyncio`/`httpx` — the MCP layer does not know HTTP exists. Also
  split *what happened* (`SyncResult`) from *how it is phrased* (formatting).
- *State ownership:* `paprika_client` is now the **sole mutator** of `_cache_populated`
  — ownership is exclusive and **structural**. `server.py` cannot touch the flag, so
  the cache invariant is enforced by architecture, not convention. The missing-`global`
  failure mode flipped from **silent (A)** to **loud `UnboundLocalError` (B)**, caught
  by all 9 orchestration tests.

**One-line synthesis:** A built the boundary; B sealed it. Structural separation
created the rooms; logical extraction made state ownership exclusive and enforced.

#### Concepts learned
- **Import/monkeypatch discipline (precise rule)** — from-import only names never
  monkeypatched (constants, pure helpers); reference via the module anything that is
  patched, so the lookup resolves on the module dict at call time and the patch shows
  through. The same principle the production code follows.
- **Same error, opposite detectability** — a missing `global` is *silent* when the
  function only writes the flag (dead function-local; A) but *loud* when it also reads
  it (`UnboundLocalError`; B). Read+write makes the invariant self-checking.
- **Make illegal states unrepresentable** — moving sole ownership of `_cache_populated`
  into one module converts a remembered rule ("clearing the cache must reset the flag")
  into a boundary the code enforces. Correctness as architecture, not discipline.
- **Typed return contracts** — a dataclass (`SyncResult`) separates *what happened*
  (structured data, client concern) from *how it is phrased* (presentation). Tests
  assert `result.added == 1`, not `"1 added" in result` — decoupled from copy, and the
  on-ramp to typed models (Pydantic / SQLite rows) at Stage 2.5+.
- **Structural vs logical refactor** — A moved files (boundary); B moved logic across
  the boundary (sealing). Distinct operations, distinct risk profiles.

#### Design decisions made
- **Option A then B, B immediately after** — A is the minimal safe move (pure file
  split, clean git checkpoint); B completes separation. Doing B now rather than at
  Stage 2.5 because it is the natural completion of the same refactor and yields the
  clean MCP-only surface that Pieces 1–3 bolt onto.
- **`SyncResult` as a dataclass, not a dict** — typed/documented contract, fail-fast
  on field errors, on-ramp to schema modeling at 2.5. Small practical gain today; the
  point is establishing the pattern while it is cheap.
- **Validation stays in `sync_recipes`, not duplicated into `sync()`** — `sync()`
  trusts a valid mode per its documented precondition; the wrapper guards the boundary.
- **Stage 2 scope deliberately widened** — launchd + per-device auth pulled forward
  from Stage 6, and the `server.py` split pulled forward from Stage 2.5 into Piece 0.
  Documented as a deliberate decision (see DEV_PLAN), not scope creep.

#### Process / tooling
- **Doc-update timing** — run **one** doc pass after B, not between A and B: A is a
  deliberately transitional state that B is about to undo; documenting it then redoing
  it is waste. The git commit (not the doc update) is the rollback checkpoint. Capture
  A and B as labeled sub-entries in one session block.
- **effort vs thinking are separate settings** — effort = thoroughness budget; thinking
  = visible reasoning trace. Use both for architecture/design and debugging; neither for
  mechanical work. `/effort high` at the start of complex Claude Code sessions. Plan
  mode = Shift+Tab ×2 (or `/plan`); read-only enforced at the tool level; approve the
  plan to execute; resets to off on restart.

### 2026-07-16 — Stage 2 Piece 1: Config + Transport Auto-Detection · Doc-Process v2

**Commits:** `35517e5` (Piece 1) · `83e009b` (doc-process v2 install)

#### What was built
- `config.py` — new third module. Frozen `ServerConfig` dataclass +
  `ServerConfig.from_env(env: Mapping)`. Value-authoritative transport
  selection: `MCP_TRANSPORT` unset → stdio; set → validated against
  `{stdio, streamable-http}`; unknown/empty → `ValueError`. Host/port
  resolution + validation scoped to the streamable-http branch only;
  stdio never inspects `MCP_HOST`/`MCP_PORT`. Fail-closed default host
  `127.0.0.1`. `from_env` reads only the injected mapping, never `os.environ`.
- `server.py` — reintroduced `import os`; `__main__` resolves
  `ServerConfig.from_env(os.environ)` (unused until Piece 2 wires transport).
- `.env.example` — full env-var contract (creds + MCP_* + reserved MCP_API_KEY_*).
- `.gitignore` — `.env*` + `!.env.example` (fail-safe).
- `tests/test_config.py` — 12 tests (13 cases; port parametrized x2). Suite 33 → 46.
- CLAUDE.md — Architecture updated to three modules; ownership matrix added.
- Doc Update Process v2 installed (SUMMARY + CLAUDE.md ownership section).

#### Concepts learned
- **Value-authoritative config** — unset→default, set→validate, unknown→raise;
  beats presence-only, which lets `MCP_TRANSPORT=stdio` silently run HTTP.
- **Pure injectable resolver** — `from_env(env)` on an injected mapping is
  unit-testable with plain dicts, no `os.environ` monkeypatching. Extends the
  refactor's import/monkeypatch discipline.
- **Alternative-constructor idiom** — `ServerConfig.from_env` classmethod
  (the `datetime.fromisoformat` family); vs a free function is stylistic only.
- **Config record vs data record** — `ServerConfig` (validated + factory) and
  `SyncResult` (pure data) are the same typed-contract-at-a-boundary family,
  different jobs.
- **Fail-closed defaults** — `127.0.0.1` over `0.0.0.0`; a misconfigured `.env`
  fails unreachable, not wide-open.
- **Configuration vs domain constants** — `config.py` owns what "varies by
  environment"; domain constants (`PAPRIKA_API`, `MAX_QUERY_LENGTH`) stay by
  use. Split on cohesion / rule-of-three / import-graph, not line count.
- **Functions vs classes (the ladder)** — pure fn → typed record at a boundary
  (NOT a state question) → stateful class owning invariants → hierarchy/Protocol
  (rarest). Inheritance is the tail, not the dog.
- **Invest at boundaries, defer internals** — the disciplined-investment tell:
  hardening a seam others depend on (contract, interface, test seam) vs buffing
  a cheap-to-change internal.
- **Worktrees vs. `git stash`** (via dialogue) — a worktree is a second working
  directory (isolated checkout over a shared object DB) for concurrent work;
  stash parks uncommitted changes and re-applies through three-way merge (clobber
  risk if the base moved). Isomorphic to parallel processes with independent
  working memory over a shared append-only log — the substrate under Claude Code
  subagent / parallel-session isolation.

#### Design decisions made
- Transport string `streamable-http` (explicit) over `http` alias.
- Value-authoritative over presence-only (reversed a locked decision — see Decision Log).
- Port validation branch-scoped, not global (symmetry with unvalidated host).
- Resolver in new `config.py`, not `server.py` (reversed locked plan).
- Doc-process v2: two-tier (continuous typed scratchpad + piece-boundary batch pass).
- Ownership matrix canonicalized in CLAUDE.md.

#### Process / tooling
- **"Locked rules" → implementation guidelines** — revisit only on new info or
  principle conflict; record the reversal + reason (Decision Log is the ledger).
- **HANDOFF is a derived VIEW** — always regenerated, never authored into directly.
- **Doc-pass apply mechanic** — splits on the git boundary: the project chat
  authors; Claude Code applies, apostrophe-greps, and commits in-repo files
  (apply/verify/commit stay atomic in the repo); either chat writes out-of-repo
  global memory directly (read-before-write); auto-memory is the memory system's.
  Canonical in CLAUDE.md `## Document ownership`.

---

### 2026-07-22 — Stage 2 Piece 2: Transport Wiring

**Commits:** `3e21a04` (rename) · `bd5462e` (wiring) · `b988025` (CLAUDE.md arch) ·
`3c31c1e` `17e25c3` `b41eea2` (CI-watch hook: never-fired → over-fire → caveat)

#### What was built
- **Piece 2 — transport wiring.** `_run_kwargs(config)` feeds `mcp.run(**kwargs)`;
  host/port **omitted** (not `None`) in stdio because `run()` forwards
  `**transport_kwargs` to `run_stdio_async()`, which has no such params and raises
  `TypeError` on unexpected keywords. Suite 46→51. `3e21a04` (rename) +
  `bd5462e` (wiring); CI green.
- **Transport contract value renamed** `streamable-http` → `http` across
  `config.py`, `test_config.py`, `.env.example`, `README.md`, `CLAUDE.md`.
- **CI-watch hook fixed twice** — never-fired (`3c31c1e`): permission-rule syntax
  sat in `matcher`, which filters tool *name* only; moved to `if`. Over-fire
  (`17e25c3`): an `if` pattern more specific than a bare command name also fires on
  any command containing `$VAR`/`$()`/backticks, so it reported stale CI on
  unrelated commands; added a stdin-payload gate. Caveat documented (`b41eea2`).
- **CLAUDE.md architecture accuracy** (`b988025`).
- **HANDOFF pace-preference sync** (`69c47bd`) — working-style/pace guidance
  synced from `working_principles` memory into the handoff view.
- **CLAUDE.md CI Notes corrected + upstream comment** (`c9656a9`) — commented on
  anthropics/claude-code#79616 (same symptom, wrong JSON shape); corrected the
  in-repo CI Notes to document `matcher` (tool-name only) vs. `if`
  (permission-rule syntax, evaluated per subcommand).

#### Concepts learned
- **Kwargs passthrough is not kwargs filtering** — a framework accepting `**kwargs`
  at one layer and named params at the next has no "ignored when irrelevant"
  behavior. The caller must branch; omission, not `None`, is the contract.
- **Untestable-by-construction code** — logic inside `if __name__ == "__main__":`
  is never imported, therefore never tested. Extracting the branch to a
  module-level function is what makes it assertable at all.
- **Signature-guard tests** — `inspect.signature(...).bind_partial(...)` pins a
  third-party calling convention so a dependency upgrade fails loudly in CI rather
  than silently at deploy. Justified by the soft floor (`>=3.2.4`), not a hard pin.
- **Framework config can shadow project config** — FastMCP reads the project's own
  `.env` with prefix `FASTMCP_` (settings.py:140-141; ENV_FILE at :20), so
  `FASTMCP_*` keys become live framework config bypassing our resolver. Hence
  passing `transport` explicitly + the `.env.example` warning.
- **Translator placement** — an adapter speaking a framework's calling convention
  belongs on that framework's side of a module boundary, even when it restates an
  invariant the other side encodes. Local visible duplication beats distributed
  hidden coupling.
- **Unit vs. integration** — the line is *crossing a real I/O boundary* (socket,
  disk, subprocess), not how many components are wired. `from_env` → `_run_kwargs`
  is a wide *unit* test.
- **Compatibility aliases need something to be compatible with** — accepting
  `streamable-http` alongside `http` would add a normalization layer for zero
  existing consumers and break the 1:1 env-value ↔ `ServerConfig.transport` map.
- **Append-only ledgers are not stale docs** — a Decision Log entry recording a
  since-reversed decision must not be edited; the superseding entry is appended.
  Distinguish *history* (append-only) from *views* (regenerated).
- **Authentication ≠ authorization ≠ tenancy** — identity, permission, and data
  partitioning live in different layers. Bearer tokens are a perimeter, not a
  partition; tenancy needs the principal to reach the data layer and the schema to
  have somewhere to put it.
- **A stale-closed upstream issue matching your symptom is weak evidence** —
  #55889 was misattributed as the cause of the never-firing hook from 2026-06-01
  to 2026-07-21 (~2 months) purely because the symptom matched. Matching symptoms
  are not matching causes: verify your own config *first*, then look upstream.
  Recurred this session — three wrong theories about the Filesystem connector
  outage, ultimately resolved by direct config inspection (the finding: no
  standalone `mcpServers` entry; provisioned via `coworkUserFilesPath`).

#### Design decisions made
- Transport contract value `http`, reversing 2026-07-16 (see Decision Log).
- `streamable-http` rejected as an alias, not silently accepted.
- `_run_kwargs` in `server.py`, not `config.py` (see Decision Log).
- `MCP_` env prefix retained over `FASTMCP_` — `FASTMCP_*` are live framework
  config in the same `.env`; one owner per variable.
- Two commits split on "what happened": contract rename vs. wiring.
- `MCP_HOST` validation + integration tests deferred to Piece 3.

#### Process / tooling
- **Two-Claude split validated at the plan checkpoint** — plan mode caught a false
  fact in the chat-authored spec (`settings.transport` defaults to `"stdio"`, not
  `"http"`, settings.py:257), closed an open flag by source read (banner uses
  `Console(stderr=True)`, cli.py:246 — cannot corrupt stdio framing), and traced a
  doc blast radius the spec under-scoped.
- **Ownership boundary held** — Claude Code edited the three Claude-Code-owned
  files carrying the old literal, routed the five project-chat-owned occurrences to
  the scratchpad instead of reaching across.
- **Filesystem connector outage (EXTERNAL)** — multi-day; discovery succeeded,
  execution failed with bare `Tool execution failed`, no deny-reason. Servers were
  provably healthy (`tools/list` handshakes, no `tools/call` ever arriving). Fixed
  via process kill + cache clear + connector toggle (off, ≥10s, on) in main
  Settings. **Config finding:** Filesystem has no standalone `mcpServers` entry —
  provisioned via top-level `coworkUserFilesPath`, so its lifecycle is Cowork's.
  Root cause not isolated (several variables changed at once).
- **CHANGELOG.md:67 — leave, do not rewrite.** It asserts the hook fails due to
  #55889; that was accurate-at-the-time history, corrected chronologically by
  `3c31c1e` at the next release. Same append-only principle as the Decision Log,
  recorded here so a future reader doesn't "fix" it.

---

### 2026-07-23/24 — Step 2: docs/ Staging Site Reorganization

#### What was built
- **Staging folders** (`b514720`) — `docs/spec/` + `docs/session/`, gitignored
  contents with tracked README keepers; `.gitignore` mirrors the
  `.env*`/`!.env.example` pattern; `git check-ignore` verified both directions before
  staging so only the keepers land.
- **DOC_PROCESS.md v3 + STAGE_02.md** (`f460e3d`) — process extracted from SUMMARY
  (now a one-line pointer); stage plan migrated in-repo as a living doc with three
  corrections against the desktop source (SSE cutoff, value-authoritative config,
  status 0–2 done / 3 next) and a repo-wins-on-detail precedence rule.
- **CLAUDE.md rewrite + HANDOFF v3** (`16f6813`) — matrix rows, proxy-framed executor
  rule, Scratchpad protocol section, transient-folder carve-out, session-start
  pointer. Plus the out-of-repo `working_principles.md` apply (executor bullet +
  `memory` type) — part of the pass, in no commit.

#### Concepts learned
- **Joint authorship is a smell.** The fix is separating *proposing* from *authoring*
  — pull-request shape: anyone proposes, one maintainer merges.
- **Two-way visibility, one-way write.** Visibility enables synthesis; write access
  creates joint ownership. Conflating them was the error.
- **Assign authorship by principle, not reachability.** The connector outage would
  have blocked memory updates under the old "either chat writes" rule, or assigned
  authorship by accident of availability.
- **Structure is justified when two or more things of the same kind differ by one
  attribute** — the discriminator for structure vs. unnecessary complexity. Two
  scratchpads differing only by author meets it.
- **Migration resurrects corrected errors — and so can documenting them.** The desktop
  stage plan carried the SSE claim fixed at `945631b` plus two further stale points;
  verbatim copy would have re-imported all three. The sharper executor-side sub-case:
  the first STAGE_02 draft quoted the erroneous strings verbatim *while explaining the
  fixes*, and the verification grep caught it. **A doc that guards against a string
  must not contain that string.**
- **A mechanism can exist and still fail on delivery.** The capture-continuously
  principle was already actor-agnostic in `working_principles.md`; only Claude Code
  auto-loads it. The gap was delivery, not content.
- **Any tool that "helpfully" formats text is a hazard for files that get parsed.**
  `open -t` dodges smart-quote substitution; same class as `Filesystem:edit_file`
  converting straight apostrophes to curly. Verify by hex when it matters.
- **A scratchpad holds un-routed material only.** Seeding or capture must exclude
  bullets already routed in the same pass, or the next pass routes them twice —
  duplicate entries in an append-only ledger. Delete-on-consume applies at the bullet
  level, not just the file level.
- **An instruction raised in prose rather than written as a numbered spec item gets
  dropped.** The un-routed-material rule was stated in dialogue, never entered the
  Step 2 spec, and did not reach DOC_PROCESS.md v3.
- **A process change installed by a pass cannot govern that pass.** Claude Code worked
  most of Step 2 under v2 because the scratchpad protocol landed at `16f6813`, the
  final commit. Expect the first pass under any new capture rule to be partially
  ungoverned; plan the retro-seed as part of the rollout, not as a repair.
- **A "no stale references" check must target the exact live path, not the bare
  string.** Scoping to `docs/session_update.md` gave zero; two historical SUMMARY
  entries (222, 261) mention the string in append-only history and are protected.
  Verification must not force edits to the ledger it is auditing.
- **A pass's full scope is not its commits.** The out-of-repo memory edit and the
  gitignored chat seed were applied but never staged; reporting only "3 commits" would
  under-count the work. Name uncommitted applies explicitly so the boundary stays
  auditable.

#### Process / tooling
- **v3 doc process is live** — author-scoped scratchpads, transient `docs/spec/`, the
  empty-folder invariant, and one-author-per-file with the git boundary demoted to a
  proxy for authorship.
- **The ritual caught its own gap on first use.** Appending to the chat scratchpad
  surfaced that the un-routed-material rule never reached DOC_PROCESS.md — the
  transfer-efficacy check (B3) firing informally on day one, before it was formally
  scheduled.
- **The empty-folder invariant worked as designed.** A non-empty `docs/session/` after
  Step 2 correctly signalled an unprocessed boundary; it was read as a defect before
  it was read as the signal it is.
- **Ordering constraint applied for the first time** — Claude Code seeded its
  scratchpad, then stopped appending until after the apply, so the chat reconciliation
  saw a stable file.
- **First spec routed through `docs/spec/`** rather than pasted, closing the
  copy-paste handoff that `working_principles.md` flags as a cost.

---

### 2026-09-22 to 2026-09-24 — Pass 20260922: Doc Process v4 and Piece 3 Design

**Commits:** C1-C10 plus close-amendment rounds; the full list is in the archived close
report (`docs/_archive/retired_20260922/code_report_20260922.md`)

#### What was built
Doc process v4, installed as Pass A. Stages renumbered 1-7 with one version tag per
stage (`4e16d35`). The Decision Log moved to a root `DECISIONS.md` ledger, which gained
32 lines from this pass (`9ccd3a1`). Lifecycle folders `docs/_archive/`,
`docs/_inbox/`, `docs/_auxiliary/`, and `docs/registers/` added with README keepers and
gitignore rules (`8fa814c`). Deferred items from five documents consolidated into
`docs/registers/deferred.md` (26 rows), with `docs/registers/open_questions.md` (4) and
`docs/_auxiliary/ideas_20260922.md` (7) (`1867395`). `docs/DOC_PROCESS.md` replaced by
`docs/SOP.md` (`c57b6aa`). CLAUDE.md gained the session-start block, the file-class
table, and the v4 ownership matrix (`ea01cf6`). STAGE_02 folded Pieces 4 and 5 into
Piece 3 (3a auth, 3b health, 3c CI gate) with the `TokenVerifier` extension point and
the `MCP_HOST` rule (`68ea72e`). `docs/HANDOFF.md` retired and the Piece 3 design
proposal seeded in `docs/_auxiliary/` (`240d300`).

#### Design decisions made
> One line each, in ledger order; full lines in [DECISIONS.md](../DECISIONS.md).
- (2026-08-01) Claude Code's scratchpad exempt from show-diff-and-await-approval (Art)
- Stages renumbered 1-7 (2.5 becomes 3; later stages move up one)
- One stage, one version tag (v0.2.0 is Stage 2 alone)
- Pieces 4 (health) and 5 (tests + CI gate) fold into Piece 3
- `MCP_HOST` validation stays in Piece 3 as its own commit
- Piece 3 extension point is a `TokenVerifier` subclass, not middleware
- New fourth module `auth.py`
- `ServerConfig.api_keys: tuple[DeviceKey, ...]`, http-branch scoped; token `repr=False`;
  bytes encoding in `auth.py`
- `create_server(config)` factory, as a structural commit before auth
- Zero API keys in http mode raises `ValueError`
- Empty device suffix, empty token, or duplicate token raises `ValueError`; no minimum
  length
- `/health` bypass locked by a guard test, not a code comment
- pytest markers `integration` (runs in CI) and `live` (excluded via `-m "not live"`)
- Auth HTTP tests via Starlette's `TestClient` with `json_response=True`; no new
  dev dependency
- Doc process v4: archive replaces delete-on-consume; `_inbox/` carryovers;
  `_auxiliary/` temporary files
- Pass identity: START date `YYYYMMDD` plus `_pN`
- `DOC_PROCESS.md` becomes `SOP.md`; CLAUDE.md opens with a session-start block;
  one-line seed prompt
- `DECISIONS.md` at repo root is the decision ledger
- `HANDOFF.md` retired (condition: measure the opening read at Pass B's start)
- Scratchpad types v4: `DEFERRED:` added; `FLAG:` narrowed to the other actor's call
- Capture floor ratified: capture if it would change a decision or be lost otherwise
- The v3 ordering contradiction resolves by a `## Post-reconciliation` section
- Cross-reference discrepancies go to the commit message body
- Chat-side backup read path is `secure-shell`, read-only set only
- No hard cap on session-start/close step counts
- Process revamp is Pass A; Piece 3 is Pass B in a new chat
- Transient naming: `<actor>_scratchpad_<pass>.md`, `spec_<subject>_<pass>.md`,
  `carryover_<pass>.md`
- (2026-09-23) Registers at `docs/registers/`; `_archive/`, `_inbox/`, `_auxiliary/`
  under `docs/`
- (2026-09-23) Ledger file name `DECISIONS.md`
- (2026-09-23) `IDEA:` distinct from `DEFERRED:`; the axis is vetting
- (2026-09-23) `MCP_HOST` accepts IP literals only; `0.0.0.0` and `::` rejected
- (2026-09-23) A pass resumes in the same chat and the same Claude Code session until
  closed
- (2026-09-23) The chat audits the close report before archive, not from the archive;
  close amendments become commits inside the pass (raised by Art; close amendment)
- (2026-09-23) Deferred row 1 covers README.md's intro and SUMMARY.md's Executive
  Summary (Art, in Claude Code)
- (2026-09-24) A ledger's non-dated living sections are structure, not history: they
  follow the stage map; only dated entries are frozen
- (2026-09-24) Close amendments are applied as one commit per round, not one per item
- (2026-09-24) Model by pass type: Fable 5.1 for stage starts, new architecture, process
  changes, and structural-pass audits; Opus 5.5 for settled design passes; Code on Opus
  5.5 (Art)
- (2026-09-24) Effort is the lever after model; Extra used, never Max; the report's
  next-pass line names model and effort (Art)
- (2026-09-24) Carryover gains the chat as a post-close writer; every entry carries
  author and date (Art)
- (2026-09-24) The staleness process is designed in a short process pass after Pass B
- (2026-09-24) Transfer-audit adjudication: five rules restored to SOP and CLAUDE.md,
  six drops accepted, two narrowed STAGE_02 clauses restored
- (2026-09-24) Commit-count lines are count-free and point at the archived close report
  (Code)
- (2026-09-24) Round 4 approved in advance; Code proceeds to S13/S14 after Art's diff
  review

#### Concepts learned
- **Toolset namespace collision** (2026-07-24) — two toolsets with overlapping
  semantics and identical absolute paths collide. The Step 2 spec was written with
  `create_file` (Claude's container) instead of `Filesystem:write_file` (Art's
  machine); it succeeded on the wrong machine and reported success, a true and useless
  result. Every file operation on Art's machine goes through `Filesystem:*`, verified
  by a follow-up listing rather than the write's return value.
- **Three layers in FastMCP auth** — `Middleware` (MCP-message layer, wrong for
  headers); `RequireAuthMiddleware` + `AuthenticationMiddleware` (ASGI,
  framework-supplied, the right layer); `TokenVerifier` (the policy the middleware
  calls). We write the policy; the framework supplies the interceptor.
- **Custom routes sit outside auth** — `create_streamable_http_app` wraps only the MCP
  route in `RequireAuthMiddleware`; `custom_route`s are added outside it, so `/health`
  is unauthenticated by construction and "explicit, not accidental" needs a guard test.
- **`StaticTokenVerifier` is not the seam** — it does a dict lookup and
  self-documents as not for production; subclassing `TokenVerifier` is the right seam.
- **Composition root** — a factory makes tool functions plain and registers them at
  construction; constructor injection beats post-construction mutation of a public
  attribute even when the framework reads it lazily.
- **The in-process client cannot test HTTP auth** — `fastmcp.Client` bypasses HTTP;
  the test must drive the real ASGI app; the 401 path needs no lifespan, the success
  path does.
- **Four copies of a living list is worse than none** — "deferred items live only in
  HANDOFF" was the wrong diagnosis; they lived in four places (SUMMARY, DEV_PLAN,
  STAGE_02, HANDOFF). A register is the fix; the instinct was right.
- **Import mechanisms, not ceremony** — from a sibling project, import mechanisms;
  the test for each imported step is the failure it prevents here.
- **Split types on the axis that changes the write action** (2026-09-23) — not on the
  most visible attribute; Art found the vetting axis where the chat had split on
  target.
- **Deferred vs ideas maps to register vs temporary file** (2026-09-23) — rows close
  in a register; files close in `_auxiliary/`.
- **Transfer loses verification** (2026-09-23) — transferring a procedure's actions
  without its verification steps and sign-off points reproduces the shape and loses
  the safety; audit the transfer by asking, for each check in the source, where it
  landed in the copy.
- **The close-amendment mechanism** (2026-09-23) — a `## Close amendments` section
  appended to the in-flight spec is what makes the audit gate actionable: it gives a
  finding a place to become a commit inside the pass that owns it.
- **Completion greps must be path-scoped** (2026-09-24) — `--include='*.md'
  --exclude-dir=_archive --exclude='SUMMARY.md' ...`; a line-content `grep -v` on the
  output drops any hit whose line also mentions an excluded name. Code found the
  spec's own check hiding a hit. Same class as "a zero count is a claim".
- **Diff a replacing appendix against what it replaces** (2026-09-24) — an appendix
  that replaces a section must be diffed against that section for dropped items, not
  only read for correctness; two Piece 5 test cases fell out of Appendix E that way.
- **Effort levels, not "extended thinking"** (2026-09-24) — in the Claude app, Effort
  (Low/Medium/High/Extra/Max) is the thinking-budget lever; "extended thinking" is an
  API-side frame. Correction from Art.
- **The transfer audit paid for itself** (2026-09-24) — 9 of 71 rules were dropped;
  3 of those plus 2 checklist items plus 1 tension were worth restoring, and none were
  visible from the outside. A structural pass ends with this table, not with a feeling
  that it went well.

#### Process / tooling
- **Upstream issue resolved** (2026-07-24) — the comment on
  anthropics/claude-code#79616 (CI-watch hook, wrong JSON shape; the comment itself is
  recorded under 2026-07-22) resolved the issue upstream. Art's first public GitHub
  interaction; a candidate for the blog/LinkedIn build narrative.
- **MCP timeouts** (2026-09-23) — `Filesystem` and `secure-shell` calls timed out at
  4 minutes each (three calls, about 18:30-18:45 EDT) after working earlier. Two
  servers failing identically pointed at the Desktop app; the chat reported and
  stopped rather than writing the spec from recall. Both recovered after Art checked
  the app.

### 2026-09-24 to 2026-10-05 — Pass 20260924: Stage 2 Piece 3 (Auth, Health, CI Gate)

**Commits:** spec commits 1-11 and the close commits; the full list is in the archived
close report (`docs/_archive/retired_20260924/code_report_20260924.md`)

#### What was built
Stage 2 Piece 3 in eleven commits. A `create_server(config)` composition root replaced
the import-time global (`cbecf02`). Per-device bearer tokens: every
`MCP_API_KEY_<DEVICE>` becomes a frozen `DeviceKey` (token kept out of `repr`; zero
keys, an empty suffix, an empty, non-ASCII, or shared token raise), checked by
`auth.py`'s `DeviceTokenVerifier` with bytes `hmac.compare_digest` (`dd83656`).
`MCP_HOST` must be an IP literal and never bind-all (`307707a`). `integration` and
`live` markers, strict markers, CI on `-m "not live"`, and an in-process HTTP auth
suite (`075e434`). An unauthenticated `GET /health` pinned by a guard test
(`2b36625`). Deferred row 2's client tests (`3af3a38`). Docs for the new contract
(`df0f433`). Three widenings after review: `starlette` declared (`df2a923`),
`get_token`'s single `ValueError` without the body (`e8bd72e`), straight quotes in
error messages (`36a9979`). README and the executive summary refreshed (`9355efe`).
Suite 51→89, CI green on every push; mutation checks on the key tests; live socket
runs confirmed `/health` and `/mcp`.

#### Design decisions made
> One line each, in ledger order; full lines in [DECISIONS.md](../DECISIONS.md).
- (2026-09-25) `from_env` validates host, port, keys; every http-mode config test
  carries a valid key so no test encodes the order (Art)
- (2026-09-25) The marker/CI commit lands before the `/health` commit (Art)
- (2026-09-25) `ubuntu-latest` stays; `ubuntu-24.04` is a one-line rollback (Art)
- (2026-09-25) `api_keys` defaults to `()`; `DeviceKey(device, token)` (chat; stood)
- (2026-09-25) `/health` returns exactly `{"status": "ok"}`; the version question goes
  to Stage 7 with `/info` (Art)
- (2026-09-25) Strict markers, shipped as `strict_markers = true` (Art)
- (2026-09-25) Deferred rows 2 and 3 pulled into Piece 3; docs became commit 7 (Art
  delegated)
- (2026-09-26) The HANDOFF retirement stands; open_questions Q1 closes (Art)
- (2026-09-26) Non-ASCII tokens rejected at config load (Art chose Code's option (a))
- (2026-09-26 and 2026-09-27) Pass cadence: design and every beat in the chat first,
  Art runs the whole spec in Claude Code, the chat reviews at the end, a piece recap
  before the close; in anomalies, ask Art (Art)
- (2026-09-28) `starlette` declared as a direct dependency (Art)
- (2026-09-28) `get_token` raises one `ValueError` naming the missing key, never the
  body (Art)
- (2026-09-28) Curly quotes in error messages straightened (Art)
- (2026-09-30) Deferred row 3 retargeted to the first piece with a Paprika write path
  (Art)

#### Concepts learned
- **Composition root** — importing `server` builds nothing; `create_server(config)`
  wires everything at construction. Mutating `mcp.auth` afterwards would work only
  because FastMCP reads it lazily, and would still be wrong: the revocation test needs
  two configured instances side by side.
- **Finding the extension point** — sort the candidate layers by what each can see,
  pick the narrowest seam whose question matches yours (`verify_token`: "is this token
  valid, and who is it?"), and read the framework on both sides of the hook.
- **`compare_digest` and bytes** — `==` stops at the first differing byte and leaks
  the match position; `compare_digest` raises on non-ASCII `str`, so both sides are
  bytes; the first-match loop's leak is accepted and stated; the duplicate check at
  config load uses `==` because the threat model decides, not the operation.
- **Secrets in self-description** — `repr=False` keeps the token out of `repr`;
  errors name the variable and never the value; the guarantee's scope is stated
  (`asdict`, debuggers, and locals still see it); data minimization.
- **Parse with the owning type; fail closed** — `ipaddress.ip_address` decides "is it
  an address", `is_unspecified` decides "is it permitted"; the default is the narrowest
  exposure.
- **Test tiers, markers, and the in-memory client trap** — tiers by the I/O boundary
  crossed; FastMCP's in-memory client bypasses HTTP and cannot test auth; markers are
  metadata, `-m` is policy, strict markers make a typo an error.
- **Structural vs explicit bypass** — `/health` sits outside the auth-wrapped subtree
  by construction; a guard test pins both sides on one app object.
- **Lock, decide, change** — commit 6 locked `get_token`'s bare `KeyError` as found;
  commit 9 changed the behaviour and its lock together after Art's decision.
- **Documentation surfaces and triggers** — contract and orientation are commit-bound,
  narrative and status close-bound, full consistency a stage sweep; one authoritative
  surface per fact.
- **Running threads A to J** — read both sides of the seam; construction-time wiring;
  deny is a deliberate path; threat model decides; state a guarantee's scope; parse
  with the owning type; prove the test can fail; own it or pin it; lock, decide,
  change; bind each surface to its trigger
  (`docs/_auxiliary/teaching_method_20260927.md`).
- **`mcp.tool(fn)` is the decorator's path** (Code) — in FastMCP's default function
  mode it returns `fn` and stamps `fn.__fastmcp__`, so repeated `create_server` calls
  are idempotent and the tools stay plain functions.
- **`verify_token` is async; `AccessToken`'s shape** (Code) — read from installed
  FastMCP 3.2.4: the SDK model plus `claims`; its repr prints the token.
- **pytest 9 `strict_markers`** (Code) — `--strict-markers` became an override for a
  new ini option; placed in `addopts` it did not enforce in a probe;
  `strict_markers = true` does.
- **Re-read before resuming** (Code) — a resumed session reads the spec's newest
  section and the other actor's newest entries first; this pass, they restored
  per-commit approval for commits 8 to 10.

#### Process / tooling
- **Connector contention** (2026-09-25 to 2026-09-27) — two project chats using the
  secure-shell connector at once time one of them out; Art found the root cause. One
  project chat at a time on the local connectors until a long-term fix.
- **Model switches by usage cap** (2026-09-27, 2026-09-28) — the chat moved from
  Fable 5.1 to Opus 5.5 (Extra) when Fable usage ran out, and back for the end of the
  pass.
- **Claude Code 2.1.285 mid-pass** (2026-09-29) — `claude --resume <session-id>` from
  the repo directory kept one Claude Code session per pass across the update.
- **"Test recipe account"** (2026-09-30) — Art's own Paprika account (a proper subset
  of his wife's recipes, without the temporal data), which also holds a recipe named
  "test recipe" from Stage 1.
- **`ubuntu-latest` kept** (2026-09-25) — see DECISIONS.md; the CI hook reports the
  first run after 2026-10-19.

### 2026-10-06 to 2026-12-17 — Pass 20261006: Evidence Record, Pass Cadence and the Designer Rename (doc process v4.1)

**Commits:** spec commits 1-6 and the close commits; the full list is in the archived
close report (`docs/_archive/retired_20261006/code_report_20261006.md`)

#### What was built
A process pass in six commits; no code change (suite 89, CI green on every push).
"The chat" became "the designer" and a chat a session, in every living document
(`8ebf840`). Rules in `CLAUDE.md`, `docs/SOP.md` and two folder READMEs are worded
for all actors (`07a4a62`). `docs/registers/evidence_record.md`, with its form in its
own header and nine seed records, and a provisional `docs/registers/capabilities.md`
(`7e44d1a`). `docs/SOP.md` v4.1: the `EVIDENCE:` type, two pass types, and section 8,
the pass cadence and the learning close (`ccda79d`). `DESIGNER_PROJECT_INSTRUCTIONS.md`,
the tracked copy of the designer's installed instructions (`31414cd`). The planned-pass
table in `project_development_plan.md`, with every open register row naming its pass
(`ce1a76e`). Close commits: 31 ledger lines and deferred row 38 (`100cdad`);
`evidence_record_20260924.md` closed and archived, `teaching_method_20260927.md`
section 7, ideas rows 16-20 and three wording fixes (`6435c94`); this entry; the plan
update.

#### Design decisions made
> One sentence per group of the pass's 31 lines; full lines in [DECISIONS.md](../DECISIONS.md).
- **The Evidence Record** (lines 1-12) — a Register in the indexed two-part shape whose
  header carries the form, with Art as its subject, `hit`, `miss` or `mixed` events,
  two date axes and an `Archive` pointer, no purely optional field, nine seeds and no
  backfill, cross-project columns left to the aggregator, and `capabilities.md` as a
  stub (Art).
- **The rename and wording** (lines 13-18) — "the designer" and "session" for all
  actors, names that state a role, rules worded for all actors, and the designer's
  installed instructions tracked at the root and compared after a change (Art).
- **The cadence** (lines 19-21, 25) — design lesson, implementation lesson, end review,
  learning close and close, with three capture layers, a defined stage sync, and doc
  process v4.1 (Art; v4.1 the designer).
- **Planning** (lines 22-24) — every hanging item is scheduled with the planned-pass
  name as join key, Piece 6 comes next, and there are two pass types (Art).
- **Working rules** (lines 26-31) — rulings are asked only where they change direction,
  read-only git and new default models wait for deferred row 38, a session may be
  compacted from a note, `ubuntu-latest` stays, and Claude Code's three departures were
  approved (Art; Claude Code).

#### Concepts learned
- **Class, layer and shape** — three separate axes of a file: the edit rule, the
  position in the content flow, and the storage form; paprika now names class and
  shape.
- **What a pull-by-pointer aggregator needs** — a stable ID, a per-record updated date,
  fixed field keys and documented enums.
- **A capture type is a destination** — a new type must name its own write action.

#### Process / tooling
- **Dormancy** — the pass ran 72 days with idle gaps of 45 and 22 days; the cost was
  re-confirmation (Art could not recall whether ER-003's two halves were separate
  ideas).
- **Career Refresh is now Career Hub** (2026-11-20).
- **Ubuntu 26** (2026-12-17) — the first CI run on `ubuntu-26.04` was green (run
  50209294641); `ubuntu-latest` stays.
- **Session retention** — Claude Code resumed its session by ID after 72 days because
  `~/.claude/settings.json` sets `cleanupPeriodDays: 3650` (the default is 30 days).
- **Compaction** (2026-12-17) — the designer's session was compacted once, from a
  compaction note; three approved wordings that were never written to disk had to be
  re-drafted.
- **Spec gates** — Claude Code found two defects in the spec's commit 2 gate (a `\|`
  alternation that matches nothing through its grep wrapper; a pattern that matched
  its own replacement text); the count-word measure of 2026-11-23 (16 lines) was
  corrected to 18.
- **Rulings load** — the pass wrote 31 ledger lines against 15 in pass 20260924, from
  84 DECISION entries against 15; Art flagged the ruling load as too high (DECISIONS.md
  2026-12-17, the rulings line).

---

## Decision Log

Moved to [DECISIONS.md](../DECISIONS.md) on 2026-09-22 (pass 20260922).

---

## Open Items & Reminders

### TODO (immediate — Stage 2 next)
- [x] Tool input validation — FastMCP/Pydantic behavior
- [x] `sync_recipes` tool — incremental (hash diff) + full refresh; `_cache_populated` flag
- [x] `search_recipes` scope decision — title-only for Stage 1; deferred to Stage 5
- [x] README: Demo section — MP4 via GitHub user-attachments CDN
- [x] **v0.1.0 tagged and released**
- [x] **Stage 2 Piece 0 — refactor complete** (commits `24c9d45` structural split,
  `090c099` Option B); `server.py` = MCP only, `paprika_client` owns sync + cache;
  33 tests, CI green
- [x] **Stage 2 Piece 1 — env-driven `ServerConfig` + value-authoritative transport auto-detection** (`config.py`, `test_config.py`; suite 33→46; CI green `35517e5`)
- [x] **Stage 2 Piece 2 — transport wiring**; `_run_kwargs` adapter; suite 46→51; CI green (`3e21a04`, `bd5462e`)
- [x] **Step 2 — docs/ staging-site reorganization**; v3 process, author-scoped scratchpads, in-repo living stage plans, one-author memory model (`b514720`, `f460e3d`, `16f6813`)
- [x] **Stage 2 Piece 3 — auth, health, CI gate** (Pieces 4 and 5 folded in); suite
  51→89; pass 20260924 (`cbecf02` … `9355efe`)
- [x] **Process pass 20261006: Evidence Record, pass cadence and the learning close,
  the designer rename (doc process v4.1)** (`8ebf840` … `ce1a76e`)

### Stage completion release workflow (manual until Stage 5-6)
Run this at the end of every stage, before moving to the next:
```bash
git tag vX.Y.Z
git push origin vX.Y.Z
uv run git-cliff --output CHANGELOG.md
git add CHANGELOG.md && git commit -m "chore: update changelog for vX.Y.Z"
git push
```

### Recurring check-ins (every 2-3 sessions)
- [ ] Where does the tool/LMM boundary sit today? Has it shifted?
- [ ] Context sizing calibration — is relevance density intuition improving?
- [ ] Edge cases: are any reasoning/synthesis tasks candidates for tools?
- [ ] Progress recalibration — honest assessment vs. typical developer output
- [ ] Scope discipline — are future-stage ideas staying flagged, not built?
- [ ] Architecture check-in — how has overall paprika-agent architecture evolved?

### Deferred ideas (flagged, not forgotten)

Deferred items live in [docs/registers/deferred.md](registers/deferred.md) and unvetted ideas in [docs/_auxiliary/ideas_20260922.md](_auxiliary/ideas_20260922.md) (consolidated 2026-09-22, pass 20260922).

### Resources to pursue
- *Designing Data-Intensive Applications* — Kleppmann (systems design)
- ADRs (Architecture Decision Records) — as project architecture matures
- TDD formalization — test-first as a discipline, not just a habit

---

## Doc Update Process

Process: [docs/SOP.md](SOP.md) (doc process v4.1, 2026-12-17). Decisions:
[DECISIONS.md](../DECISIONS.md) at the repo root. Pointer updated 2026-12-18 (close,
pass 20261006).
