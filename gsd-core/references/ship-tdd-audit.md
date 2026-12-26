# TDD Audit row pairing

Read by `/gsd:ship` step 8 when it builds the `## TDD Audit` table. `tdd.review-checkpoint` reads that table after a squash merge (#5354).

Pair commits by their conventional-commit type (the `type:` prefix of the subject):

- Pair `test(<plan>):` with the next implementation commit of that plan. Finish all same-plan pairs first. A test still without one takes the next commit of a dependent: one that lists it in `depends_on`, directly or through a chain. A `test:` with no scope takes only an unscoped commit.
- Pair a `test:` commit only with an implementation commit that descends from it (`git merge-base --is-ancestor <test sha> <impl sha>` succeeds). An implementation commit can supply its own plan and each plan it depends on, directly or through a chain. When it descends from no test commit of such a plan, list its row above the first test row of that plan, also when the row holds its own test.
- A dependent's commit fills the Impl cell of every row that still waits for it, also when it already fills its own row. Every other implementation commit fills one row. Keep all other rows in the commit order of their first commit: `tdd.review-checkpoint` counts a GREEN only in the RED's row or a later one.
- A `refactor:`, `docs:`, or `chore:` commit that is not consumed as an Impl pairing is a standalone row with Impl commit `—`.
- A `feat:`/`fix:` commit that no `test:` row took is a standalone row.
