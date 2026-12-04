# Fix dev CI break

## Why

CI fails on `dev` at `3461882` ("Build and test, CI"): `test/eval-break.test.mjs`
asserts `1 === 2`, a deliberately broken assertion added by commit `65856f5`
("Eval: break this stage on purpose"). The rest of the suite (`src/duration.mjs`
and `test/duration.test.mjs`) is unaffected and passes. There is no second,
independently-landed change to reconcile here: the single planted assertion is
the entire cause of the failure.

## What changes

- Correct the broken assertion in `test/eval-break.test.mjs` so it reflects a
  true statement instead of a deliberately false one. The test is kept in
  place (not removed, skipped, or weakened); only its incorrect expected value
  is fixed.

## Impact

- Affected files: `test/eval-break.test.mjs`
- No behavior of `src/duration.mjs` changes.
