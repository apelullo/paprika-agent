# Evidence record

> **Register** (correct in place with a date; IDs never reused; the file never closes).
> **Shape:** indexed two-part: this header, the index, `next number:`, one `### ER-NNN`
> section per record, nothing else. This file is the canonical project-level form;
> other projects copy it with an empty index. Cross-project columns and the skills
> mapping belong to the aggregator (Career Hub), not to this file.
>
> **Purpose.** A dated log of where Art's judgement showed (hits) and where it missed,
> for calibration, and the source for the claims in `capabilities.md`. Misses are
> required, or the record recalibrates nothing. The subject is always Art; `author`
> says who wrote the record. `DECISIONS.md` records what was decided; this records
> who saw it.
>
> **Axes.** `Assessed`: the date the record passed a recap or later review and carries
> every field required at `Assessed`; blank until then. `Promoted`: the date it was
> consumed into a capability; blank until then. A row closes when both dates are
> filled. **`Archive`:** the `CAP-NNN` in `capabilities.md` that consumed it; the row
> and its section never move.
>
> **Event.** `hit`, `miss` or `mixed`. A `mixed` record is one judgement with a right
> half and a wrong half; `hit` and `miss` state each, and `correction` gives the right
> reading. When the hit and the miss belong to separate concepts, the instance is
> written as two records, one `hit` and one `miss`, each naming the other in
> `evidence`.
>
> **Section fields**, one per line, in this order. Keys and enumerated values are
> lowercase snake_case. No field is purely optional: each is required in every record,
> for an event type, or once the record is `Assessed`. For a field required at
> `Assessed`, the designer proposes a value with its evidence and Art rules.
>
> - `author`: `designer`, `code` or `art`.
> - `event`: `hit`, `miss` or `mixed`.
> - `date`: `YYYY-MM-DD HH:MM` and the zone abbreviation, read from the machine; the
>   date alone when the time was not recorded.
> - `discovery`: one or more of `real_time`, `recap`, `review`, `retrospective`,
>   `close_assessment`; a record gains values as it is revisited.
> - `context_prior`: what came before, in sequence.
> - `context_instance`: the instance in Art's words, quoted; where none were captured,
>   a description that opens with `(paraphrase)`.
> - `hit` (for `mixed`): what was right.
> - `miss` (for `miss` and `mixed`): what went wrong: what Art took to be true, or did.
> - `correction` (for `miss` and `mixed`): the correct reading, and the concept to
>   clear up.
> - `domain`: one or more of `architecture`, `process`, `testing`, `security`, `scope`;
>   primary first.
> - `subdomain` (at `Assessed`): from the vocabulary below.
> - `drew_on` (at `Assessed`): the skills or knowledge the instance rested on, in plain
>   words; for a new skill, the nearest prior knowledge it built on; for a miss, the
>   prior model that misled.
> - `enables` (at `Assessed`): what the instance unlocked, in plain words; for a miss,
>   what the correction unlocks.
> - `is_new` (at `Assessed`): `y` or `n`, whether the skill was new to Art.
> - `evidence`: typed pointers, `kind:ref`; kinds `git`, `decisions`, `register`,
>   `scratchpad`, `file`, `std`. A pointer names a file as it exists: scratchpads from
>   pass 20261006 and earlier are named `chat_scratchpad_<pass>.md`, and archived
>   scratchpads are local files, not in the repository.
> - `star` (at `Assessed`): `S: | T: | A: | R:`.
> - `updated`: the date of the last in-place correction.
>
> The index `Description` is one line, 120 characters at most.
>
> **Subdomain vocabulary** (grows by use): architecture: `separation_of_concerns`,
> `boundaries`, `composition`, `fail_safe_defaults`,
> `structural_vs_conventional_invariants`, `interface_contracts`, `dry` · process:
> `capture`, `routing`, `staleness`, `sequencing`, `roles`, `read_over_infer`,
> `verification`, `root_cause` · testing: `isolation`, `tiers`, `guard_tests`,
> `negative_tests`, `locking_vs_changing_behaviour` · security: `secrets_handling`,
> `auth`, `exposure`, `constant_time_comparison` · scope: `deliberate_widening`,
> `deferral`, `drift_detection`.

| ID | Description | Assessed | Promoted | Archive |
|---|---|---|---|---|
| ER-001 | Caught an unverified test count presented as verified | | | |
| ER-002 | Questioned an overstated objection to a `/health` version field; the real constraint surfaced | | | |
| ER-003 | Reasoned the runner pin-or-float trade-off from first principles; one half right, one half wrong | | | |
| ER-004 | Noticed the workflow had drifted to per-commit review, named its cost and asked why | | | |
| ER-005 | Found the root cause of the connector timeouts after the designer's wrong correlate | | | |
| ER-006 | Piece 3 recap accurate on every verifiable claim about commits 1, 2, 7, 8 and 9 | | | |
| ER-007 | Read the decorator as the fragile part; `@mcp.tool()` and `mcp.tool(fn)` are the same call | | | |
| ER-008 | Separated file class from file shape; corrected the claim that evidence rows have no lifecycle | | | |
| ER-009 | Reversed the funnel: the project owns its form; the aggregator owns the mapping and the parser | | | |

next number: 10

### ER-001
- author: designer
- event: hit
- date: 2026-09-24
- discovery: real_time
- context_prior: The designer restated a carryover FLAG ("3 vs 5 tests") as its own finding, unverified.
- context_instance: "I always prefer we verify things from reading the source rather than inference, especially since I gave you secure-shell tools for targeted reads." (Art)
- domain: process
- subdomain: read_over_infer, verification
- drew_on: scientific method, data validation
- enables: auditing AI-produced claims for provenance before acting on them
- is_new: n
- evidence: scratchpad:chat_scratchpad_20260924.md (2026-09-24 MEMORY, 2026-09-25 IDEA); file:tests/test_config.py; decisions:2026-09-25 `from_env` validates host, then port, then keys
- star: S: a test count was cited from memory | T: choose the validation order | A: required a source read first | R: the design's own count was wrong too; the rule was adopted for all actors
- updated: 2026-11-25

### ER-002
- author: designer
- event: hit
- date: 2026-09-25
- discovery: real_time
- context_prior: The designer objected that a version field in `/health` would be a moving target for its test.
- context_instance: (paraphrase) Art questioned the objection instead of accepting it. The objection was overstated, since the test can read the version from the same source as the route, and the real constraint surfaced only because he pushed: the project is a uv virtual project with no `[build-system]`, so `importlib.metadata` cannot serve a version.
- domain: architecture, testing
- subdomain: interface_contracts
- drew_on: scientific skepticism
- enables: version single-sourcing handled as a packaging decision (deferred row 30)
- is_new: n
- evidence: scratchpad:chat_scratchpad_20260924.md (2026-09-25 DECISION, 2026-09-25 IDEA); decisions:2026-09-25 `/health` returns exactly `{"status": "ok"}`; file:uv.lock; register:deferred 30
- updated: 2026-12-17

### ER-003
- author: designer
- event: mixed
- date: 2026-09-25
- discovery: real_time
- context_prior: `ubuntu-latest` was due to move to Ubuntu 26 on 2026-10-19; the pass had to choose between pinning a runner version and watching the first run.
- context_instance: (paraphrase) With no prior knowledge of runner images, Art reasoned the pin-or-float trade-off from first principles.
- hit: the instinct that pinning only puts off the fix.
- miss: he took a pinned runner to be frozen, so that nothing breaks.
- correction: a pinned major version still receives image updates, and its deprecation forces a larger change later.
- domain: process, scope
- subdomain: sequencing
- drew_on: first-principles reasoning
- is_new: y
- evidence: scratchpad:chat_scratchpad_20260924.md (2026-09-25 DECISION, 2026-09-25 IDEA); decisions:2026-09-25 `ubuntu-latest` stays; file:.github/workflows/ci.yml
- updated: 2026-12-17

### ER-004
- author: designer
- event: hit
- date: 2026-09-26
- discovery: real_time
- context_prior: The designer had begun reviewing each commit as it landed; nobody had flagged the change from the established cadence.
- context_instance: Art named what the cadence is for: it lets him "focus better on each actor's role and the bridge between them (architectural design learning first, design-guided implementation learning second, post implementation review bridging both concepts last)". He asked why the workflow had changed rather than adapting to it.
- domain: process
- subdomain: roles, sequencing
- drew_on: instructional design
- enables: the pass cadence with a piece recap, recorded as a decision
- is_new: n
- evidence: scratchpad:chat_scratchpad_20260924.md (2026-09-26 MEMORY, 2026-09-26 IDEA); decisions:2026-09-26 and 2026-09-27 pass cadence
- updated: 2026-12-17

### ER-005
- author: designer
- event: hit
- date: 2026-09-26
- discovery: real_time
- context_prior: Two connector outages on 2026-09-25 happened while Claude Code was running, and the designer logged that as a possible correlate.
- context_instance: (paraphrase) Art found the cause: two project sessions using the secure-shell connector at the same time make one of them time out. A third outage matched, and the designer's correlate was withdrawn.
- domain: process
- subdomain: root_cause
- drew_on: isolating variables
- is_new: n
- evidence: scratchpad:chat_scratchpad_20260924.md (2026-09-25 EXTERNAL, 2026-09-26 EXTERNAL); file:docs/SUMMARY.md (Connector contention)
- updated: 2026-12-17

### ER-006
- author: designer
- event: hit
- date: 2026-10-05
- discovery: recap
- context_prior: Art wrote a recap of Piece 3 after the implementation; the designer checked it against the shipped files.
- context_instance: "**composition root idea**: everything the server depends on is wired in one place, when the object is created, and nothing is changed afterwards" (Art, from the recap)
- domain: process
- enables: an observation for the teaching method, n=1 and confounded by order and fatigue: commits taught with full beats (1, 2) produced detailed recall; pared-down beats (3 to 6) produced titles only
- is_new: y
- evidence: scratchpad:chat_scratchpad_20260924.md (2026-10-05 recap, verbatim; 2026-10-05 IDEA); register:ER-007 (the recap's one framing error)
- updated: 2026-12-17

### ER-007
- author: designer
- event: miss
- date: 2026-10-05
- discovery: recap
- context_prior: In his Piece 3 recap Art described the decorators as the fragile part of the old design: "decorators felt fragile, like relying on remembering code comments to keep track of the tools".
- context_instance: "my misunderstanding of the differences between using the @mcp.tool() decorator and mcp.tool(tool)" (Art, who chose this instance for the record)
- miss: he read the decorator as the fragile part of the old design, a registration mechanism that could lose track of the tools.
- correction: `@mcp.tool()` and `mcp.tool(fn)` are the same call, one path through `LocalProvider.tool`, and both register tools reliably. Commit 1 changed when and on what that call runs: before, at import time on a module global; after, at construction time on a configured instance.
- domain: architecture
- subdomain: composition
- is_new: y
- evidence: scratchpad:chat_scratchpad_20260924.md (2026-10-05 recap; 2026-10-05 IDEA); scratchpad:code_scratchpad_20260924.md (2026-09-25 LEARNED); file:server.py; register:ER-006
- updated: 2026-12-17

### ER-008
- author: designer
- event: hit
- date: 2026-10-06
- discovery: real_time
- context_prior: The designer proposed a new file class for this record, arguing that evidence rows have no lifecycle and that a register must be a table.
- context_instance: "class defines the rules, shape defines how the data/information needs to be stored" (Art). He also corrected the lifecycle claim: "evidence eventually gets upgraded to capabilities".
- domain: process, architecture
- subdomain: separation_of_concerns
- drew_on: the separation of file class from file shape that Art built in Career Hub
- enables: one Register rule covering two shapes; this file's indexed two-part shape; `capabilities.md` as the fate of a closed row
- is_new: n
- evidence: scratchpad:chat_scratchpad_20261006.md (2026-10-06 DECISION, 2026-10-06 LEARNED); file:CLAUDE.md (File classes)
- updated: 2026-12-17

### ER-009
- author: designer
- event: hit
- date: 2026-10-06
- discovery: real_time
- context_prior: The proposal had every project carry the skills mapping in its own record, for the aggregator to read.
- context_instance: "the projects should not need to worry about any of this" (Art). Each project owns one canonical project-level form; the aggregator owns the cross-project form, the mapping and the parser.
- domain: architecture
- subdomain: boundaries, interface_contracts
- drew_on: pipeline design
- enables: a record form with no cross-project columns; the `Program` column and the skills mapping left to the aggregator
- is_new: n
- evidence: scratchpad:chat_scratchpad_20261006.md (2026-10-06 DECISION, 2026-11-23 DECISION)
- updated: 2026-12-17
