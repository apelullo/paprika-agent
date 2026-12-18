# Session scratchpads

Continuous typed capture, one file per author and pass. One writer per file; every
file is readable by all actors.

| File | Sole author | Read by |
|---|---|---|
| `code_scratchpad_<pass>.md` | Claude Code | all actors |
| `designer_scratchpad_<pass>.md` | the designer | all actors |
| `code_report_<pass>.md` | Claude Code (written at close) | all actors; the designer audits it before archive |

`<pass>` is the pass identifier (SOP.md section 1). Lifecycle: archived at the close
of the pass into `docs/_archive/retired_<pass>/`. An empty `session/` (this README
only) means no pass is in flight. Creation is a property of the append. No actor
edits another's file; the designer reconciles its own entries against Claude
Code's (a logical merge, never a textual one). Contents are gitignored.
