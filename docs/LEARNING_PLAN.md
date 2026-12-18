# Learning Plan

> Sequenced learning goals balancing Art's interests, optimal knowledge
> integration, and the natural progression of the project.
> Updated as milestones are hit and new concepts are introduced.

---

## Guiding Principles

1. **Learn by building** — every concept is anchored to a real implementation
   decision in this project, not an abstract exercise
2. **Why before how** — understand the problem a pattern solves before
   implementing it
3. **Spiral learning** — concepts reappear at increasing depth (e.g. caching
   appears as in-memory dict → SQLite → Redis → CDN)
4. **Honest sequencing** — defer concepts that require foundations not yet
   laid; flag them clearly rather than skipping them silently
5. **Relevance density over volume** — in learning as in context windows,
   tightly relevant material at the right moment beats exhaustive coverage
   too early; sequence for maximum integration, not maximum coverage

---

## Recurring Check-ins (Every 2-3 Sessions)

These questions should be revisited periodically — they don't have permanent
answers and must be recalibrated as the project and AI landscape evolve:

- **Tool/LLM boundary** — has it shifted since last check? Are any current
  tools candidates for native LLM reasoning? Are any LLM reasoning steps
  candidates for tools?
- **Context sizing intuition** — are relevance density tradeoffs being made
  deliberately? Is the intuition for "too large for context" improving?
- **Edge cases** — are any reasoning, synthesis, or judgment tasks becoming
  complex enough to warrant tool calls (e.g. structured scratchpad,
  chain-of-thought as an inspectable step)?
- **Scope discipline** — are Stage 7 ideas staying flagged rather than
  implemented? Is the current stage's learning arc being completed first?
- **Progress recalibration** — honest assessment of what's been built vs.
  what a typical developer would have at this point; correct for
  underestimation bias
- **Architecture check-in** — how has the overall paprika-agent architecture
  evolved? Is the "extend naturally, not replace" principle holding?
- **Boundary integrity** — are defined boundaries still clean, or has knowledge
  leaked across them? Audit: `config.py` framework-free? `paprika_client` still
  sole mutator of `_cache_populated`? `SyncResult` still separating what-happened
  from how-it's-phrased? Doc ownership matrix honored (no unique facts authored
  into regenerated views)? A leak is often invisible until named — the itch that
  something is "off" is the signal to look.

---

## Stage 1 — MCP Foundations ✅ COMPLETE

**Goal:** Solidify the request/response loop, tool design, and server
lifecycle before adding network complexity.

### Completed
- [x] MCP tool anatomy (`@mcp.tool()`, async, type annotations, docstrings)
- [x] Module-level state and server process lifetime
- [x] N+1 query problem and eager cache population
- [x] Inverted index for O(1) lookup
- [x] Lazy initialization pattern
- [x] Conventional commits and commit hygiene
- [x] git-cliff: conventional commits drive changelog generation
- [x] pytest: unit tests, monkeypatching, async mocking with pytest-httpx
- [x] Pre-commit hooks (ruff lint + format + advisory staleness check)
- [x] GitHub Actions CI pipeline (ruff + pytest gates)
- [x] Race condition awareness (CI polling solution)
- [x] Tool design philosophy — why tools beat LLM reasoning for retrieval
      (context scarcity, determinism, composability, latency/cost)
- [x] The shifting tool/LLM boundary — current rule of thumb and why it
      must be periodically reassessed
- [x] Relevance density — context quality is signal-to-token ratio, not
      raw size; a foundational concept for all future context design
- [x] Function composition via structured tool output vs. probabilistic
      reasoning output
- [x] Architecture thinking — "did you think about tomorrow while building
      today?"; intentionality about change; restraint is as important as
      decisions made
- [x] README design — Quick Start, Architecture, staleness discipline
- [x] MIT license — open source norms; public repo requirements
- [x] AI tool division of labor — the designer vs. Claude Code; when to
      use `/context` vs. `/clear`; context bloat diagnosis

### Remaining (before Stage 2)
- [x] **Tool input validation** — FastMCP uses Pydantic v2; type coercion
  handles wrong types; semantic errors (empty, oversized) require manual
  guards; `ValueError` surfaces cleanly to the LLM
- [x] **Unit vs. integration tests** — unit tests verify logic; integration
  tests verify wiring; DRY: test the helper once, test each caller once
  for the connection; don't re-test logic through every caller
- [x] **Constants vs. config files** — module-level constant when
  environment-invariant; promote to env var when it needs to differ across
  environments or be user-configurable
- [x] **Hash-based sync and boolean sentinel flag** — content fingerprint
  detects edits without timestamps; `_cache_populated` separates "never
  populated" from "populated but empty"; sentinel is cleaner than
  conflating cache state with population state
- [x] **Regression tests** — written after a bug is found and fixed;
  guard against the same bug returning; `test_sync_recipes_full_refresh
  _repopulates_after_flag_reset` is the first regression test in this project
- [x] **`pytest.mark` and mocked vs. live integration tests** — `@pytest.mark.anyio`
  changes how a test runs; custom marks change when/where it runs: `integration`
  (runs in CI) and `live` (excluded via `-m "not live"`)
- [x] **Call counter pattern in tests** — monkeypatching with a list;
  `assert fetch_calls == []` is more explicit than relying on httpx_mock
  to error on unexpected requests
- [x] **Plan mode vs. direct execution** — plan mode when prompt leaves
  meaningful decisions to Claude Code or touches 3+ files; skip when
  prompt fully specifies behavior and follows existing patterns
- [x] **Architectural seam awareness** — sensing that `server.py` does two
  things (MCP server + Paprika API client) before being able to articulate
  it formally; Stage 3 will force the split
- [x] **Search system design — field ambiguity** — without semantic
  understanding, multi-field search adds noise not signal; the right
  solution is semantic search (Stage 5), not more fields
- [x] **Tool selection ambiguity as a design cost** — if the LLM has
  to guess between two tools on fuzzy signals, complexity moves into
  the tool boundary, which is invisible and harder to debug
- [x] **Test behavior contracts, not message copy** — assert the
  invariant, not specific wording; copy designed to change produces
  false negatives if tested literally
- [x] **GitHub README video embedding** — `<video>` tags only render
  with `user-attachments/assets/` URLs; drag-drop via issue editor is
  the only reliable method; 10MB limit requires compression first
- [x] **Git tag management** — deleting/moving remote tags; publishing
  Draft releases; `gh release list` for state inspection
- [x] **ffmpeg basics** — `libx264 -crf 28` for screen recording
  compression; CRF = quality/size tradeoff
- [ ] **Error handling patterns** — MCP-specific error surfacing vs. Python
  exceptions; when to return a string vs. raise
- [ ] **Tool docstring design** — docstrings as LLM contracts; how wording
  affects tool selection and parameter passing
- [ ] **Type annotation depth** — `dict | str`, `list[str] | str`; when to
  define a dataclass or TypedDict for richer structure
- [ ] **Context sizing intuition (calibration #1)** — first deliberate
  assessment of what "too large for context" means in practice; revisit
  at each stage until intuition is demonstrably accurate

---

## Stage 2 — Local Network Deployment (Current)

**Goal:** Understand client/server separation, network protocols, and
service configuration before cloud introduces additional abstraction.

### Concepts to learn
- [ ] **TCP/IP basics** — ports, sockets, IP addresses; why `localhost` ≠
  LAN IP; what "binding" a server means
- [ ] **HTTP as a protocol** — request/response cycle at the wire level;
  headers, status codes, body encoding
- [ ] **MCP transport layer** — stdio vs. SSE vs. HTTP; which transport to
  use for local network vs. cloud
- [ ] **Service configuration** — environment-based config; separating dev
  vs. prod settings
- [ ] **`systemd` or `launchd`** — running the server as a background
  service that survives reboots
- [ ] **Local network security** — binding to LAN IP vs. 0.0.0.0; firewall
  basics; why you don't expose auth endpoints on a LAN without protection
- [ ] **Tool/LLM boundary check-in #1** — with networking in place, do any
  new tool candidates emerge? Does the boundary look different from both
  sides of the network?

### Separation of concerns / state ownership (companion beat to networking)
> Added 2026-06-25 via the `server.py` refactor (Piece 0) — a deliberate, documented
> addition to Stage 2's networking focus.
- [x] **Structural vs logical refactor** — moving files (boundary) vs moving logic
  across a boundary (sealing); distinct operations and risk profiles.
- [x] **Make illegal states unrepresentable** — single-owner state enforced by
  architecture beats an invariant you must remember; correctness as structure.
- [x] **Separation of concerns, made provable** — a clean boundary is observable
  (`server.py` no longer importing `asyncio`/`httpx` is proof the boundary holds).
- [x] **Typed return contracts** — a dataclass at a layer boundary separates *what
  happened* from *how it is phrased*; assert fields, not message copy; on-ramp to
  Pydantic / SQLite models at Stage 3.
- [x] **Import/monkeypatch discipline** — from-import only never-patched names;
  module-reference anything patched (the patch must resolve on the module dict at
  call time); the same missing-`global` error is silent on write-only, loud on read+write.
- [ ] **Factory test fixtures** — mutation-safe shared test data via a fixture factory
  in `tests/conftest.py`; flagged for just before the Stage 3 schema change.

### Config & design (Piece 1, 2026-07-16)
- [x] **Value-authoritative config selection** — unset→default, set→validate, unknown→raise; vs presence-only footgun.
- [x] **Pure injectable resolver** — `from_env(env: Mapping)`; unit-testable without monkeypatching; extends import/monkeypatch discipline.
- [x] **Alternative-constructor idiom** — `ServerConfig.from_env` classmethod; free-function equivalent is stylistic.
- [x] **Config record vs data record** — `ServerConfig` (validated + factory) vs `SyncResult` (pure data); same typed-contract family.
- [x] **Fail-closed defaults** — `127.0.0.1` over `0.0.0.0`; fail-closed > fail-open.
- [x] **Configuration vs domain constants** — `config.py` owns environment-varying config; split on cohesion/rule-of-three, not line count.
- [x] **Functions vs classes ladder** — pure fn → typed record (not state) → stateful class owning invariants → hierarchy/Protocol (rare).
- [x] **Invest at boundaries, defer internals** — disciplined-investment heuristic.

### Git & parallel-work model (Piece 1, 2026-07-16, via dialogue)
- [x] **Worktrees vs. `git stash`** — a worktree is a second working directory (isolated
  checkout over a shared object DB) for concurrent work; stash parks uncommitted changes
  and re-applies through three-way merge (clobber risk if the base moved). Isomorphic to
  parallel processes with independent working memory over a shared append-only log — the
  substrate under Claude Code subagent / parallel-session isolation.

### Transport wiring & design (Piece 2, 2026-07-22)
- [x] **Kwargs passthrough is not kwargs filtering** — a framework taking `**kwargs` at
  one layer and named params at the next has no "ignored when irrelevant" behavior; the
  caller must branch, and omission (not `None`) is the contract.
- [x] **Untestable-by-construction code** — logic inside `if __name__ == "__main__":` is
  never imported, so never tested; extracting it to a module-level function is what makes
  it assertable.
- [x] **Signature-guard tests** — `inspect.signature(...).bind_partial(...)` pins a
  third-party calling convention so a dependency upgrade fails loudly in CI, not silently
  at deploy; justified by a soft version floor rather than a hard pin.
- [x] **Framework config shadowing project config** — FastMCP reads the same `.env` with
  prefix `FASTMCP_`, so `FASTMCP_*` keys become live framework config bypassing the
  project resolver; pass `transport` explicitly and warn in `.env.example`.
- [x] **Translator placement at module boundaries** — an adapter speaking a framework's
  calling convention belongs on that framework's side of the boundary, even when it
  restates an invariant; local visible duplication beats distributed hidden coupling.
- [x] **Unit vs. integration (the real line)** — crossing a real I/O boundary (socket,
  disk, subprocess), not component count; `from_env` → `_run_kwargs` is a wide *unit* test.
- [x] **Compatibility aliases need existing consumers** — accepting `streamable-http`
  alongside `http` would add a normalization layer for zero consumers and break the 1:1
  env-value ↔ `transport` map.
- [x] **Append-only history vs. regenerated views** — a Decision Log entry for a reversed
  decision is not edited; the superseding entry is appended. History ≠ view.
- [x] **Authn ≠ authz ≠ tenancy** — identity, permission, and data partitioning are
  distinct layers; bearer tokens are a perimeter, not a partition. (Forward beat to Piece 3
  / Stage 3.)

### Doc-process & collaboration architecture (Step 2, 2026-07-23/24)
> Process and documentation-architecture concepts (not Python), from turning `docs/`
> into a lifecycle-by-location staging site and running the process on itself.
- [x] **Joint authorship is a smell** — separate *proposing* from *authoring*
  (pull-request shape: anyone proposes, one maintainer merges).
- [x] **Two-way visibility, one-way write** — visibility enables synthesis; write access
  creates joint ownership. Conflating them was the error.
- [x] **Assign authorship by principle, not reachability** — the git boundary is a proxy
  for one-author, not the rule; name the author where there is no commit.
- [x] **Structure is justified when ≥2 things of the same kind differ by one attribute** —
  the discriminator for structure vs. unnecessary complexity.
- [x] **Migration (and documentation) resurrects corrected errors** — a doc that guards
  against a string must not contain that string; verify by grep.
- [x] **A mechanism can exist and still fail on delivery** — actor-agnostic content is not
  enough if only one actor auto-loads it. Delivery is separate from content.
- [x] **Text-formatting tools are a hazard for parsed files** — smart-quote substitution
  (`Filesystem:edit_file`, some editors); verify by hex.
- [x] **A scratchpad holds un-routed material only** — delete-on-consume at the bullet
  level; exclude anything already routed in the same pass or it routes twice.
- [x] **Prose instructions get dropped; spec items must be spec items** — a rule stated in
  dialogue that never became a numbered item never shipped.
- [x] **A process change installed by a pass cannot govern that pass** — plan the
  retro-seed of any ungoverned scratchpad as part of the rollout, not a repair.
- [x] **"No stale references" targets the exact live path, not the bare string** —
  verification must not force edits to append-only history it audits.
- [x] **A pass's full scope is not its commits** — name uncommitted applies (out-of-repo
  memory, gitignored transients) so the boundary stays auditable.

### Piece 3 design + process v4 (pass 20260922)
- [x] **Toolset namespace collision** — same absolute paths on two machines;
  `create_file` succeeded on the wrong one; file ops on Art's machine go through
  `Filesystem:*`, verified by a listing.
- [x] **Three layers in FastMCP auth** — MCP-message `Middleware` (wrong layer), ASGI
  `RequireAuthMiddleware` (the framework's interceptor), `TokenVerifier` (our policy).
- [x] **Custom routes bypass auth by construction** — only the MCP route is wrapped;
  `/health` needs a guard test, not a comment.
- [x] **`StaticTokenVerifier` is not the seam** — a dict lookup, self-documented as
  not for production; subclass `TokenVerifier`.
- [x] **Composition root** — a factory registers plain tool functions at construction;
  constructor injection beats mutating a public attribute.
- [x] **The in-process client cannot test HTTP auth** — drive the real ASGI app; the
  401 path needs no lifespan, the success path does.
- [x] **Four copies of a living list is worse than none** — deferred items lived in
  four docs; a register is the fix.
- [x] **Import mechanisms, not ceremony** — each imported step names the failure it
  prevents here.
- [x] **Split types on the axis that changes the write action** — vetting, not
  target, changed the sink and the write.
- [x] **Register vs temporary file** — rows close in a register; files close in
  `_auxiliary/`.
- [x] **Transfer loses verification** — copying a procedure's actions without its
  checks and sign-off points keeps the shape and loses the safety.
- [x] **The close-amendment mechanism** — a `## Close amendments` section in the
  in-flight spec lets an audit finding become a commit inside the pass that owns it.
- [x] **Completion greps are path-scoped** — a line-content `grep -v` drops any hit
  whose line also mentions an excluded name; scope the grep by path.
- [x] **Diff a replacing appendix against what it replaces** — reading it for
  correctness misses dropped items; two Piece 5 test cases fell out that way.
- [x] **Effort levels** — in the Claude app, Effort (Low to Max) is the thinking-budget
  lever; "extended thinking" is an API-side frame.
- [x] **The transfer audit paid for itself** — a structural pass ends with a rule-by-rule
  transfer table; the restorable drops were invisible from the outside.

### Piece 3 implementation (pass 20260924)
- [x] **Composition root** — importing `server` builds nothing; `create_server(config)`
  wires every dependency at construction, so tests can hold two configured servers.
- [x] **Finding the extension point** — sort the layers by what each can see and pick
  the narrowest seam whose question matches yours (`verify_token`).
- [x] **`hmac.compare_digest` and bytes** — `==` leaks the match position; bytes make
  the comparison total; the first-match loop's leak is accepted and stated.
- [x] **Secrets in self-description** — `repr=False`, errors that name the variable and
  never the value, and the guarantee's exact scope.
- [x] **Parse with the owning type; fail closed** — `ipaddress.ip_address`, then
  `is_unspecified`; the default is the narrowest exposure.
- [x] **Test tiers, markers, and the in-memory client trap** — tiers by the I/O
  boundary crossed; the in-memory client cannot test HTTP auth; strict markers.
- [x] **Structural vs explicit bypass** — `/health` sits outside auth by construction;
  a guard test pins both sides on one app.
- [x] **Lock, decide, change** — characterization tests lock found behaviour; the
  change and its lock move together after a decision.
- [x] **Documentation surfaces and triggers** — commit-bound, close-bound, and
  stage-sweep surfaces; one authoritative surface per fact.
- [x] **`mcp.tool(fn)`, `verify_token`, and pytest 9** — read from the installed
  sources: the decorator path returns `fn`; `verify_token` is async; `strict_markers =
  true` is the enforcing form.
- [x] **Running threads A to J** — read both sides of the seam; construction-time
  wiring; deny is a deliberate path; threat model decides; state a guarantee's scope;
  parse with the owning type; prove the test can fail; own it or pin it; lock, decide,
  change; bind each surface to its trigger (`docs/_auxiliary/teaching_method_20260927.md`).

### Process pass (pass 20261006)
- [x] **Class, layer and shape** — three separate axes of a file: the edit rule, the
  position in the content flow, and the storage form; paprika now names class and
  shape.
- [x] **What a pull-by-pointer aggregator needs** — a stable ID, a per-record updated
  date, fixed field keys and documented enums.
- [x] **A capture type is a destination** — a new type must name its own write action.

---

## Stage 3: Local Database & Schema (goals authored at stage start; see DEV_PLAN.md Stage 3 and docs/registers/deferred.md rows targeting Stage 3)

---

## Stage 4 — Custom Client

**Goal:** Build a client that talks to the MCP server in code, without
relying on Claude Desktop's config format. Understand the client/server
contract from both sides.

### Concepts to learn
- [ ] **MCP client protocol** — how a client initializes a session, lists
  tools, and calls them; the JSON-RPC layer under FastMCP
- [ ] **HTTP client patterns** — `httpx` as a client (you've used it as a
  server-side caller); session management, retries, timeouts
- [ ] **Auth patterns** — bearer tokens from client perspective; storing
  and refreshing credentials safely
- [ ] **CLI design** — `argparse` or `typer`; building a usable command-line
  interface; help text as documentation
- [ ] **Configuration management** — `pydantic-settings` for typed,
  validated config from env + files
- [ ] **Context sizing check-in #1** — with a real client sending queries,
  what does actual context usage look like? Is relevance density intuition
  matching observed behavior?
- [ ] **Integration testing** — subprocess/HTTP-level tests; the test pyramid;
  marking and separating slow suites: `integration` (runs in CI) and `live` (excluded
  via `-m "not live"`). First concrete use lands in Stage 2 Piece 3 (auth).

---

## Stage 5 — Semantic Search & Embeddings

**Goal:** Implement embedding-based semantic search — highest-value,
lowest-infrastructure ML feature. Runs entirely locally.

### Concepts to learn
- [ ] **Sentence transformers** — embedding recipes into dense vectors;
  model selection tradeoffs; local inference speed vs. quality
- [ ] **Vector search** — FAISS locally; pgvector when Postgres arrives;
  same interface, swappable backend
- [ ] **Hybrid search** — combining deterministic substring with semantic
  search; configurable blend; when each wins
- [ ] **Embedding storage** — persisting vectors in SQLite; recompute
  strategy on recipe changes
- [ ] **Evaluation** — how do you know search is good? Relevance metrics,
  spot-checks, test cases with known results
- [ ] **Tool/LLM boundary reassessment** — with semantic search in place,
  which tool behaviors can move to native LLM reasoning?
- [ ] **Context sizing check-in #2** — with embedding results in context,
  is relevance density intuition matching observed behavior?

---

## Stage 6 — Recipe Recommender & Bayesian Inference

**Goal:** Build a personalized recommender using dinner history and
embedding infrastructure. Primary ML showcase.

### Concepts to learn
- [ ] **Exploratory analysis** — temporal patterns in 365+ day dinner
  history; preference drift, frequency, seasonal trends
- [ ] **Content-based filtering** — recipe similarity via embeddings
- [ ] **Bayesian preference model** — prior over preferences updated with
  each dinner; uncertainty-aware recommendations
- [ ] **Temporal modeling** — recency weighting; day-of-week and seasonal
  effects; time series on dinner history
- [ ] **MLOps foundations** — model versioning, reproducible training
  pipeline, basic drift detection
- [ ] **Tool/LLM boundary check-in #2** — with a full app in place, which
  current tools are candidates for native LLM reasoning?
- [ ] **Reasoning as a tool** — chain-of-thought as an inspectable,
  composable step; when structured scratchpads beat implicit reasoning

---

## Stage 7 — Cloud, App & MLOps

**Goal:** Package the ML system into a production-grade application.
Infrastructure wraps the ML — not the other way around.

### Concepts to learn
- [ ] **AWS fundamentals** — EC2, IAM, security groups, VPC, free tier
- [ ] **Docker** — containerization, reproducibility, `Dockerfile` anatomy
- [ ] **DNS and Route 53** — A records, TTL, dynamic IP; EC2 manager pattern
- [ ] **Reverse proxy** — nginx or Caddy; TLS termination
- [ ] **Secrets management** — AWS Secrets Manager vs. SSM vs. `.env`
- [ ] **CD pipeline** — GitHub Actions → build → push → deploy
- [ ] **Observability** — structured logging, metrics, health endpoints,
  dashboards; production metrics + ML metrics unified
- [ ] **Tool/LLM boundary check-in #3** — at this stage, LLM reasoning
  *is* the tool in many cases; how has the boundary shifted from Stage 1?
- [ ] **Context sizing check-in (final)** — is context design being made
  deliberately and accurately? Has intuition been demonstrated calibrated?

---

## Learning Anti-Patterns to Watch

- **Scope creep into future stages** — flag ideas, don't implement them early.
  *Refinement (2026-06-25):* scope discipline is not "do less," it is "be deliberate
  and **document** the decision." A reasoned choice to widen scope, recorded in the
  plan, is discipline; undocumented drift is the actual failure mode. The move is to
  update the plan to match the decision, not shrink the decision to match the plan.
- **Conceptual without implementation** — every concept should touch real code
- **Skipping the why** — if it's not clear why a pattern exists, ask before
  implementing
- **Underestimating progress** — Art has a strong tendency to undervalue
  what he's built; recalibrate frequently against the stage map above
- **Treating the tool/LLM boundary as fixed** — it shifts as models improve;
  reassess periodically rather than assuming Stage 1 answers hold forever
- **Optimizing for context size instead of relevance density** — bigger
  context is not better context; always ask "is this token earning its place?"
