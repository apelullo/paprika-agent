# Project Development Plan

## Current state (as of 2026-12-18)

**Tooling:** ruff (lint + format, rules E/F/I/B/UP/N) + pre-commit + pytest (strict markers: `integration` runs in CI, `live` excluded) + GitHub Actions CI (ruff check, ruff format, pytest `-m "not live"`) + git-cliff
**MCP tools:** `list_recipes`, `get_recipe`, `search_recipes`, `sync_recipes` (thin wrapper → `paprika_client.sync()`); plus an unauthenticated `GET /health` route in HTTP mode
**Architecture:** four modules — `server.py` (MCP tools + `create_server(config)` composition root + entry point; `__main__` runs `create_server(ServerConfig.from_env(os.environ))`), `config.py` (frozen `ServerConfig` + value-authoritative `from_env`; `MCP_HOST` IP-literal validation; per-device `DeviceKey`s), `auth.py` (`DeviceTokenVerifier`, bytes `hmac.compare_digest`), and `paprika_client.py` (Paprika API + cache + `sync()`/`SyncResult`); eager in-memory cache (`_recipe_cache`, `_name_index`, `_cache_populated`) owned solely by `paprika_client`; Paprika bearer token from `.env` credentials; per-device client bearer tokens in HTTP mode
**Stage:** 2 — Local Network Deployment (Pieces 0–3 done; Piece 3 — auth + health + CI gate — in pass 20260924; process pass 20261006 done; next: Stage 2 Piece 6)
**Doc process:** v4.1 live — procedures in `docs/SOP.md` (section 8: pass cadence and the learning close), session start in `CLAUDE.md`, decisions in `DECISIONS.md`; four registers in `docs/registers/` (`deferred.md`, `open_questions.md`, `evidence_record.md`, `capabilities.md`); three files in `docs/_auxiliary/` (`ideas_20260922.md`, `teaching_method_20260927.md`, `register_sweep_axes_20260923.md`)

## Completed milestones
- README: Architecture section
- README staleness pre-commit hook (warns, never blocks)
- `list_recipes` — fetch and cache all recipes from Paprika account
- `get_recipe` — retrieve full recipe details by name (case-insensitive, curly apostrophe normalization)
- `search_recipes` — keyword search across titles (substring + token order independence)
- ruff lint rule expansion (B, UP, N) + pre-commit integration
- CI pipeline with ruff check, ruff format, and pytest gates
- PostToolUse hook: poll loop CI status reporter after git push
- MIT license
- `git-cliff` / CHANGELOG — automated changelog from conventional commits
- Version tag map established: v0.1.0 (Stage 1) → v1.0.0 (Stage 7)
- README: Features, Quick Start, Architecture, Tech Stack, Roadmap sections
- Tool input validation — `_validate_input_string` helper + `MAX_QUERY_LENGTH` constant; raises `ValueError` with tool/param context for empty or oversized inputs
- `sync_recipes` — incremental (hash diff) + full refresh modes; `_cache_populated` flag fixes zero-recipe account re-fetch bug
- `sync_recipes` test suite — 10 tests covering cold cache, incremental add/edit/unchanged/delete/rename, full refresh, zero-recipe full refresh, flag reset regression, and invalid mode validation
- `search_recipes` empty-results message — scope hint on no match; expansion deferred to Stage 5
- `assets/` directory structure — `demos/stage_01/`, `images/`, `archive/` (gitignored); `*.mov` ignored
- README: Demo section — MP4 via GitHub user-attachments CDN
- v0.1.0 tagged and released — https://github.com/apelullo/paprika-agent/releases/tag/v0.1.0
- `server.py` refactor (Stage 2 Piece 0) — split into `server.py` (MCP) + `paprika_client.py` (API, cache, `sync()`/`SyncResult`); `sync_recipes` now validate→delegate→format; `paprika_client` sole owner of `_cache_populated`; suite 30→33; commits `24c9d45` (structural split), `090c099` (sync extraction)
- Transport wiring (Stage 2 Piece 2) — `_run_kwargs(config)` adapter in `server.py` feeds `mcp.run()`; host/port **omitted** (not `None`) in stdio because `run()` forwards `**kwargs` to `run_stdio_async()`, which has no such params; transport always passed explicitly so a stray `FASTMCP_TRANSPORT` in `.env` cannot redirect (FastMCP reads the same `.env` with prefix `FASTMCP_`). Contract value renamed `streamable-http` → `http` (exact synonyms upstream). Suite 46→51; verified live on stdio, `:8000`, `:9001`
- `config.py` + transport auto-detection (Stage 2 Piece 1) — frozen `ServerConfig` + `ServerConfig.from_env(env)`; value-authoritative `MCP_TRANSPORT` (unset→stdio, set→validated, unknown→`ValueError`); branch-scoped host/port validation; fail-closed `127.0.0.1`; `.env.example` contract; suite 33→46; commit `35517e5`
- Auth + health + CI gate (Stage 2 Piece 3, pass 20260924, Pass B) — `create_server(config)` factory as composition root (tools registered and `auth=` injected at construction); `auth.py` `DeviceTokenVerifier` over per-device `MCP_API_KEY_<DEVICE>` bearer tokens (bytes `hmac.compare_digest`; tokens non-empty, ASCII, unique; zero keys in HTTP mode is a `ValueError`); `MCP_HOST` must be an IP literal, bind-all rejected; unauthenticated `GET /health` locked by a guard test; `integration`/`live` markers with strict markers, CI `-m "not live"`, in-process HTTP auth suite; deferred row 2 client tests; widenings: `starlette` declared, `get_token` raises one `ValueError` without echoing the body, straight quotes in error messages; README and the SUMMARY executive summary refreshed (deferred row 1); row 3 (live hash test) landed as the marker only and was retargeted to the first piece with a Paprika write path; suite 51→89; Commits: spec commits 1-11 (`cbecf02` … `36a9979`, then `9355efe`) plus the close commits; the full list is in the archived close report (`docs/_archive/retired_20260924/code_report_20260924.md`)
- Doc process v4 (pass 20260922, Pass A) — stages renumbered 1-7 with one version tag per stage; `DECISIONS.md` ledger (moved from SUMMARY); `docs/registers/` (deferred, open questions), `docs/_auxiliary/`, `docs/_inbox/`, `docs/_archive/`; `DOC_PROCESS.md` → `SOP.md`; CLAUDE.md session-start block + file classes; Pieces 4-5 folded into Piece 3; `HANDOFF.md` retired; Commits: C1-C10 plus close-amendment rounds; the full list is in the archived close report (`docs/_archive/retired_20260922/code_report_20260922.md`); no code change (51 tests)
- Doc process v4.1 (pass 20261006, process pass) — the Evidence Record (`docs/registers/evidence_record.md`, nine seed records; `capabilities.md` stub); the `EVIDENCE:` type and `docs/SOP.md` section 8 (pass cadence and the learning close); "the chat" renamed "the designer" and a chat a session; actor rules worded for all actors; `DESIGNER_PROJECT_INSTRUCTIONS.md`; the planned-pass table; Commits: spec commits 1-6 plus close commits; the full list is in the archived close report (`docs/_archive/retired_20261006/code_report_20261006.md`); no code change (89 tests)

## Next actions (Stage 2)
- Piece 0 — `server.py`/`paprika_client.py` split ✅ done (`24c9d45`, `090c099`)
- Piece 1 — `config.py` + value-authoritative transport auto-detection ✅ done (`35517e5`)
- Piece 2 — transport wiring ✅ done (`3e21a04` rename + wiring commit)
- Piece 3 — auth + health + CI gate ✅ done (pass 20260924, Pass B)
- Process pass 20261006 — Evidence Record, pass cadence and the learning close, designer rename ✅ done (doc process v4.1)

Planned passes, in order. The pass name is the join key: an item lives only in its
register (`docs/registers/deferred.md` Target, `docs/registers/open_questions.md`
Blocks) or its `docs/_auxiliary/` file. This table holds the order, one line of
purpose, and row numbers as pointers; it never restates an item.

| # | Planned pass | Purpose | Rows |
|---|---|---|---|
| 1 | Stage 2 Piece 6 | MacBook Air always-on service (static IP, `.env` with per-device keys, `launchd`, LAN IP bind); opens with a refresher of Pieces 0 to 3; first full learning close | none |
| 2 | Process pass after Piece 6 | the staleness and sweep process, the teaching-method skill v1, and the SOP mechanics | deferred 34, 35, 37, 38; open_questions Q3, Q5; `ideas_20260922.md` rows 8, 9, 10, 11, 13, 15, 18, 19, 20; `register_sweep_axes_20260923.md` |
| 3 | Stage 2 Piece 7 | Claude Desktop remote config (`/mcp`, `Authorization: Bearer <device-key>`) | deferred 4 |
| 4 | Stage 2 stage sync | closes Stage 2 before the v0.2.0 release; includes the evidence review | deferred 5, 29, 32, 36 |
| 5 | Process pass before Stage 3 | project organization to industry practice | deferred 33; open_questions Q2; `ideas_20260922.md` rows 16, 17 |

## Stage roadmap
1. **MCP Tool Suite** ✅ COMPLETE — v0.1.0
2. **Local Network Deployment** — Streamable HTTP transport, per-device bearer-token auth, `GET /health`, LAN IP bind, `launchd` always-on service; `server.py` split done (Piece 0)
3. **Local Database & Schema** — SQLite persistent cache, dinner history table, dbt basics, incremental sync, deletion protection flag; `merge_recipes` tool — two-account merge (e.g. personal + spouse's account) with conflict resolution strategies: keep both, last-write-wins via timestamp, or manual override
4. **Custom Client** (compressed) — minimal Python script connecting to Stage 2 server; understand protocol from both sides
5. **Semantic Search & Embeddings** — sentence-transformers, FAISS, hybrid search, embedding storage in Stage 3 DB
6. **Recipe Recommender** — Bayesian preference model on 365+ day dinner history, temporal modeling, `recommend_recipes` tool, analytics dashboard
7. **Cloud, App & MLOps** — AWS/EC2, Docker, CD pipeline, Postgres migration, pgvector, full frontend, full CLI, observability

## Deferred items and ideas

Deferred items live in [docs/registers/deferred.md](docs/registers/deferred.md);
unvetted ideas in [docs/_auxiliary/ideas_20260922.md](docs/_auxiliary/ideas_20260922.md)
(consolidated 2026-09-22, pass 20260922). Replaces the former Future ideas, Deferred
tests, Deferred improvements, and Tooling roadmap sections.
