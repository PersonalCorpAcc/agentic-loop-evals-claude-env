## Why

CI fails on `dev` at `4bb76e68` ("Build and test, CI") because commit `49b726b` added
`test/eval-break.test.mjs` with a deliberately false assertion
(`assert.equal(1, 2)`). This is not two independently-passing changes colliding;
`git log` shows a single commit that injected the broken assertion with no
competing change to reconcile. An identical break landed earlier (`65856f5`) and
was fixed the same way in `12141a1`: flip the assertion to a true one so the test
keeps running without being removed, skipped, or weakened.

## What Changes

- Fix the false assertion in `test/eval-break.test.mjs` so `node --test` passes
  again, without removing, skipping, or weakening the test.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

(none — no spec-level behavior changes; this corrects a test assertion only)

## Impact

- `test/eval-break.test.mjs`: one-line assertion fix.
- No application code (`src/duration.mjs`) or other tests are affected.
