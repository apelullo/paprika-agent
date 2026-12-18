# Registers

Living lists whose rows have a lifecycle; the files never close. Correct in
place with a date; never reuse a number. A register has one of two shapes:

- **Table-only** (`deferred.md`, `open_questions.md`): the row is the whole record;
  a closed row moves to the file's Closed section.
- **Indexed two-part** (`evidence_record.md`, `capabilities.md`): a header, an index
  table, a `next number:` line and one `###` section per record; a closed row and
  its section stay where they are, and the row's `Archive` cell points to what
  consumed it.

`deferred.md`: vetted items with a target, reviewed at every close for
pull-forward (SOP.md section 4, step 2). `open_questions.md`: questions that
survived a pass, each naming what it blocks; an answered question gets a
DECISIONS.md line and moves to Closed. `evidence_record.md`: where Art's
judgement hit and where it missed; the form is in the file's own header.
`capabilities.md`: what Art can claim, each claim resting on evidence records;
a provisional stub.

Every open row is scheduled: its `Target` (`deferred.md`) or `Blocks`
(`open_questions.md`) cell names a planned pass from `project_development_plan.md`
"Next actions", or a later stage. The planned-pass name is the join key: the item
lives only here, and the plan lists row numbers, never the item text.
