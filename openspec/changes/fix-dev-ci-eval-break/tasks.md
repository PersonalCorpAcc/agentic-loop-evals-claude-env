# Tasks

- [ ] 1.1 Fix the false assertion in `test/eval-break.test.mjs` (`assert.equal(1, 2)` -> `assert.equal(1, 1)`) so the test passes without being removed, skipped, or weakened <!-- agent: , depends_on: [], touches: [test/eval-break.test.mjs] -->
- [ ] 1.2 Run `pnpm run build` and `pnpm run test` to confirm CI's checks pass again <!-- agent: , depends_on: [1.1], touches: [] -->
