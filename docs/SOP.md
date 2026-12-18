# SOP - Standard Operating Procedures (doc process v4.1)

> Procedures executed at a moment. Roles and rules live in `CLAUDE.md` (ownership
> matrix, file-class table); this file defines the how and the order. Any other
> location that restates a procedure will drift; those hold pointers only.
> Supersedes DOC_PROCESS.md v3 (2026-09-22, pass 20260922; v3 is in git history).
> v4.1 (pass 20261006): the `EVIDENCE:` type, section 8, and the names "the
> designer" and "session".

## 1. Pass identity

- A **pass** is one work order: one spec in `docs/spec/`. There are two types: a
  development pass (one piece) and a process pass (one process work order; a stage
  sync and an organization pass are process passes). A **session** is one actor's
  single continuous conversation; a pass has one session per actor.
- A pass may span days. Each actor resumes the pass in the **same session** until it
  is closed. A session never spans passes. A new session that finds a pass in flight
  with its own scratchpad already present stops and reports to Art.
- **Identifier:** the START date, `YYYYMMDD`, plus `_pN` for the Nth pass of that
  date (`_p2` for the second). Every transient of the pass carries it:
  `designer_scratchpad_<pass>.md`, `code_scratchpad_<pass>.md`,
  `spec_<subject>_<pass>.md`, `carryover_<pass>.md`, `_archive/retired_<pass>/`.
- **Detection:** `docs/session/` or `docs/spec/` non-empty beyond the README keepers
  means a pass is in flight; its identifier is in the existing filenames. Both empty
  means a new pass: count `docs/_archive/retired_<today>*` and add one.
- **Dates** are read from the machine (`date '+%Y-%m-%d %H:%M %Z (%A)'`) at open, at
  every resumption, and at close. A scratchpad entry is stamped with the day it is
  written; the pass identifier never changes.
- **A process change cannot govern its own pass.** The pass that installs a change runs
  under the previous version; its spec carries any override items explicitly. The new
  version governs from the next pass.

## 2. Session-start actions

The seed prompt, in full: *"Read CLAUDE.md in ~/dev/paprika-agent and execute its
session-start actions."* CLAUDE.md points here.

| # | The designer | Why |
|---|---|---|
| 1 | Read the date from the machine and state it | dates inferred from files were wrong (2026-09-22) |
| 2 | `ls` `docs/session/`, `docs/spec/`, `docs/_inbox/`, `docs/_archive/`; decide in-flight vs new pass and the identifier per section 1 | every transient filename depends on it |
| 3 | Sweep `docs/_inbox/`: read each `carryover_*.md`; its items enter this pass's scratchpad; the file archives with this pass | post-session thoughts otherwise never re-enter |
| 4 | Create `docs/session/designer_scratchpad_<pass>.md` (the first append creates it) | capture needs a file before work starts |
| 5 | Read, in order: `project_development_plan.md`; `docs/registers/deferred.md` (rows targeting the current stage and piece) and `open_questions.md`; `DECISIONS.md` lines that name the current stage or piece (grep); the current `docs/stages/STAGE_0N.md`; every `docs/_auxiliary/` file with `Status: in-progress` that names this pass; `docs/session/code_scratchpad_<pass>.md` if present | these are the sources; there is no view |
| 6 | State the pass scope in one line before design work begins | anything outside it is DEFERRED or IDEA, never silently in |

Claude Code reads CLAUDE.md automatically, then runs steps 1, 2, and 4 (its own
scratchpad), then reads `docs/spec/spec_*_<pass>.md` if present and the designer's
scratchpad.

## 3. Continuous capture

Each actor appends dated typed bullets to its own file in `docs/session/` as work
happens, never reconstructed at session end. One writer per file; every file is
readable by all actors. Format: `- YYYY-MM-DD PREFIX: one line.`

| Prefix | Captures | Routes to (at close) |
|---|---|---|
| `SHIPPED:` | built / committed | SUMMARY "What was built" |
| `DECISION:` | choice · reversed-from · reason | `DECISIONS.md` (one line) + SUMMARY "Design decisions" |
| `LEARNED:` | concept learned in dialogue | SUMMARY "Concepts learned" + LEARNING_PLAN |
| `EXTERNAL:` | outside fact changed | CLAUDE.md / DEV_PLAN / SUMMARY as relevant |
| `FLAG:` | needs another actor's call | resolved in-pass: a DECISION; unresolved at close: `docs/registers/open_questions.md` |
| `DEFERRED:` | vetted item with a target: a planned pass or a stage | `docs/registers/deferred.md` |
| `IDEA:` | unvetted idea or proposal | a new or existing file in `docs/_auxiliary/` |
| `MEMORY:` | durable cross-project principle or user insight | `~/.claude/memory/*` (Claude Code authors) |
| `EVIDENCE:` | an instance of Art's judgement: (`hit`, `miss` or `mixed`; discovery) description; domain; pointers; his words, quoted | a candidate at the learning close (section 8); on Art's pick, a new record in `docs/registers/evidence_record.md` (an index row and a `### ER-NNN` section) |

- **Floor:** capture if it would change a decision or be lost otherwise.
- **Post-reconciliation:** once the designer records its reconciliation timestamp in the
  spec header, Claude Code appends further entries under a `## Post-reconciliation`
  heading in its own file. The in-flight pass ignores them; at close they move to
  `docs/_inbox/carryover_<pass>.md`.
- **Post-close:** after archive, any actor may append to the just-closed pass's
  `docs/_inbox/carryover_<pass>.md` in the entry form
  `- YYYY-MM-DD <designer|code|art> PREFIX: one line.`; the next session-start sweep routes
  it. Every Post-reconciliation entry carries a disposition when moved:
  `(routed CAn)`, `(resolved CAn)`, or `(open: ...)`.
- **Type discipline:** a new type needs a unique write action, not a unique file.
- **Evidence:** an `EVIDENCE:` line is a candidate, not a record. The record and its
  `ER-NNN` are written through the spec after Art's pick.
- **Transfer check, first two v4 passes:** if a scratchpad is thin while good material
  sits in scrollback, the ritual needs fixing, not the file.

## 4. Session-close (the batch pass)

Trigger: the work order is done and the learning close (section 8) has run, or Art
calls the close. The order is Art's; no step runs early, is skipped, or is reordered
without his consent given in the session first.

| # | Actor | Step | Why |
|---|---|---|---|
| 0 | All | Re-read this section before starting the close | the close runs from the file, not from recall |
| 1 | Designer | Reconcile its own scratchpad against Code's (delete redundant, add for gaps, annotate overlaps); write the reconciliation timestamp into the spec header | a stale reconciliation silently drops entries |
| 2 | Designer | Review `docs/registers/deferred.md` and in-progress `docs/_auxiliary/` files for items due at the next piece; pull them into the spec or name them as the next pass's input | deferred items were forgotten when only a view listed them |
| 3 | Designer | Author `docs/spec/spec_<subject>_<pass>.md`: numbered concrete items, a commit plan, and a destination for every scratchpad entry | prose instructions get dropped; spec items must be spec items |
| 4 | Code | Read the spec and every scratchpad; cross-reference the spec against the sources; discrepancies go in the commit message body | the loop must close through a durable sink |
| 5 | Code | Apply and commit per the commit plan; apostrophe-grep before each commit | the grep is the commit gate |
| 6 | Code | Route every typed entry to its destination per section 3; verify by type count: every type present in a scratchpad has been routed | a zero count is a claim, not a pass |
| 7 | Code | Sweep `docs/_auxiliary/`: every file carries `**Status:**` and `**Closes when:**`; report `closed` candidates; flips are Art's decision; files marked `closed` move to `docs/_archive/auxiliary/closed_<pass>/` | an untagged temporary file has no lifecycle |
| 8 | Code | Move `## Post-reconciliation` entries to `docs/_inbox/carryover_<pass>.md` | the holding place for material that surfaced mid-apply |
| 9 | Code | Update `project_development_plan.md` (current state, next actions); commit | the next session's first read must be current |
| 10 | Code | Write the close report to `docs/session/code_report_<pass>.md`: HEAD, commits, test count, every cross-reference discrepancy, carryover, routing table by type, `_auxiliary` sweep, completion greps; completion greps are path-scoped (`--include='*.md' --exclude-dir=_archive --exclude='SUMMARY.md'` and so on), never a line-content `grep -v` | a report in session scrollback is lost; a file archives with the pass |
| 11 | Designer | Audit the report against the spec and every scratchpad; approve the close, or append items under `## Close amendments` at the end of the spec; the approval names the next pass's model and effort in one line, which Code records in the report | an executor closing a pass without the author's sign-off is the loop closing through one actor; a defect found after archive can only be fixed in a different pass |
| 12 | Code | Apply each amendment round as one commit; update the report; return to step 11 until the designer approves | a finding needs a place to become a commit inside the pass that owns it |
| 13 | Code | Archive: `docs/_archive/retired_<pass>/` receives every scratchpad, the close report, every consumed spec and carryover; verify both ends (destination holds the file, source is gone) | a move that checks one end can hide a collision |
| 14 | Code | Push; CI green; tell the designer the pass is archived | a close that is not pushed is not closed |

`docs/session/` and `docs/spec/` empty beyond their READMEs means closed.

## 5. Archive conventions

- `docs/_archive/` is gitignored (README keeper tracked). Git history is the backstop
  for anything that was ever committed.
- One folder per pass: `retired_<pass>/`. Closed temporary files:
  `auxiliary/closed_<pass>/`. Nothing at the `_archive/` root.
- Frozen once written: read it, add a folder at a close, nothing else.

## 6. Temporary files (`docs/_auxiliary/`)

Committed. Each file's header carries, in this order: `**Status:** in-progress |
closed`, `**Closes when:** <criterion>`, `**Last updated:** YYYY-MM-DD`. While
in-progress: the designer drafts, Code applies via the spec, replace in place; a change
that is a decision gets a DECISIONS.md line. Once closed: frozen, moved at the next
close (section 4, step 7). Creation is a property of the append: an `IDEA:` entry may
create the file it routes to.

## 7. Installation checklist (verify on any process change)

- [ ] CLAUDE.md session-start block present and pointing here
- [ ] CLAUDE.md ownership matrix rows for `DECISIONS.md`, `docs/registers/*` (each
      register by name), `docs/_auxiliary/*`, `docs/_inbox/*`, `docs/_archive/*`,
      every scratchpad, specs
- [ ] CLAUDE.md file-class table matches sections 3 to 6
- [ ] CLAUDE.md Scratchpad protocol present and matching section 3
- [ ] CLAUDE.md `docs/` carve-out exempts every transient folder (`session`, `spec`, `_inbox`)
- [ ] `.gitignore`: `docs/session/*`, `docs/spec/*`, `docs/_inbox/*`, `docs/_archive/*`,
      each with its README exception
- [ ] Project instructions (UI, Art applies): match
      `DESIGNER_PROJECT_INSTRUCTIONS.md`. A pass that changes that file writes one
      carryover line, so the next session start compares the loaded instructions with
      it; the stage sync compares them again (section 8)
- [ ] `~/.claude/memory/working_principles.md`: type list and executor rule current

## 8. Pass cadence and the learning close

The order of a pass. When the order breaks (a step runs early, late or out of turn),
the designer stops and asks Art what to do next; it does not choose a path.

| # | Who | Step |
|---|---|---|
| 1 | Art and the designer | **Design lesson.** Objectives first: what the pass designs and what Art will be able to do with it. Beats are taught as the design is made, with threads drawn across them. The spec's work order is settled here; its routing sections are written at the close (section 4, step 3) |
| 2 | Art and Claude Code | **Implementation lesson.** The whole spec in one run; Art returns to the designer only when a question comes up |
| 3 | The designer | **End review.** Everything built, read against the spec |
| 4 | Art and the designer | **Learning close** (below) |
| 5 | All actors | **Close procedure** (section 4) |

**The learning close**, in order:

1. **Recap.** Art writes a recap of the piece in his own words. The designer checks it
   against the shipped files and reports what holds and what does not.
2. **Candidate scan.** The designer lists, from every scratchpad of the pass: each
   `EVIDENCE:` entry; each `DECISION:` entry whose reversal turned on Art's judgement,
   in either direction (he overturned an actor's position, or his own position was
   overturned); each `MEMORY:` entry that quotes him; and whatever the recap check
   found. Each is a candidate hit, miss or mixed, with a lean given by the designer.
3. **Art's pick.** For each candidate the designer gives a lean on whether it enters
   the record, and proposes `drew_on`, `enables` and `is_new`. Art rules: the candidate
   becomes an evidence record, is declined, or is deferred to the next learning close
   (carried as an `EVIDENCE:` line in `docs/_inbox/carryover_<pass>.md`). Declined and
   deferred candidates are named in one `DECISION:` line; none is dropped silently.
4. **Assessment.** For each record picked, and for every earlier record whose
   `Assessed` cell is blank, the designer drafts the `star` and proposes any field
   required at `Assessed` that is still missing; Art approves, and `Assessed` takes
   the date.

Every lean in the learning close states its evidence, marks that evidence as stated in
a record or inferred by the designer, and gives a confidence. The evidence sets the
lean, for a miss as for a hit. Art rules on every one.

A process pass has no implementation lesson and no recap; its learning close is steps
2 to 4.

**The stage sync** is the pass that closes a stage, after the stage's last piece and
before its release. Its work order includes **the evidence review**: Art and the
designer read `docs/registers/evidence_record.md` across records for patterns within
and across pieces, stages and domains; for strengths, learning opportunities and gaps
in the record; for records whose reading has changed, which gain a `review` or
`retrospective` value; and for records ready for promotion to
`docs/registers/capabilities.md`. The stage sync also compares the designer's loaded
instructions with `DESIGNER_PROJECT_INSTRUCTIONS.md`.

## 9. What this is not

Not a replacement for the scratchpads (Tier 1 captures; Tier 2 routes). Not needed
for trivial changes. Not a rule book: rules and roles live in CLAUDE.md.
